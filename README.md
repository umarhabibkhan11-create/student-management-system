# student-management-system
Console-based student records system in C — grades, attendance tracking, pass/fail reports and class summary with input validation.
Student Information Management System

Because spreadsheets are for people who don't know C.

A fully-featured, menu-driven console application written in pure C that transforms raw student data into meaningful academic insights — grades, attendance warnings, class rankings, and detailed reports, all running at the speed of compiled code with zero dependencies, zero frameworks, and zero bloat.
Built from scratch as part of Programming Fundamentals (CSC103) at COMSATS University Islamabad.

What Makes This Different
Most student management programs stop at storing names and marks. This one actually thinks:

It tells you who is at risk before results day arrives
It finds your top performer and bottom scorer instantly across any class size
It validates every single input so bad data never enters the system
It presents everything in a clean, formatted table that actually fits on a terminal screen
And it does all of this with no database, no internet connection, no external libraries — just C, your compiler, and a bit of logic


Features
Add Students
Input name, roll number, marks, and attendance for each student. The system accepts any class size from 1 to infinity — there is no artificial cap on how many students you can manage. Add one student or a full lecture hall — it handles both without breaking a sweat.
Full Student Table
Displays every student in a clean, column-aligned table showing name, roll number, marks, attendance, grade, and status. Grades and warnings are calculated automatically — no manual input needed.
NAME                 ROLL NO    MARKS      ATTENDANCE   GRADE      STATUS
Umar                 1          98.00      65.00        A          WARNING
Minahil              2          96.00      83.00        A          NORMAL
Search by Roll Number
Find any student record instantly. Returns full details including name, marks, attendance, grade, and status in a clean formatted output.
Class Summary
One command gives you the full picture of your class performance:

Average marks across all students
Highest marks with the topper's name
Lowest marks with the lowest scorer's name

Instantly know where your class stands without touching a calculator.
Pass / Fail / Warning Report
Three categorised lists generated in one go:

PASS — students who scored 50 and above
FAIL — students who scored below 50
WARNING — students whose attendance is below 75% and are at risk regardless of their marks

This is the report that actually matters at the end of a semester.

Input Validation
Every single input field is protected. The system will not accept:

Marks below 0 or above 100
Attendance below 0 or above 100

It loops and re-prompts until the user enters a valid value. No crashes. No corrupted records. No silent wrong data.

Grade Scale
MarksGradeMeaning90 – 100AExcellent80 – 89BGood60 – 79CAverage50 – 59DPassBelow 50FFail

Attendance Warning: Any student below 75% attendance is automatically flagged as WARNING regardless of their grade. A student can score an A and still be at risk — the system catches that edge case every time.


How to Compile and Run
Using GCC:
bashgcc main.c -o student_system
./student_system
Using MinGW on Windows:
bashgcc main.c -o student_system.exe
student_system.exe
Using Code::Blocks IDE:
Open main.c and press F9 to build and run.
No external libraries. No setup. No configuration. If you have GCC installed, it runs.

Project Structure
student-management-system/
└── main.c    # Complete implementation — single file, zero dependencies

Technical Implementation
ConceptHow it is usedStructsstruct student groups name, roll, marks and attendance into one typeGlobal arrayArray of structs acts as an in-memory databaseFunctionsEach menu feature is its own function — clean separation of concernsString handlingfgets for safe name input, strcpy for string copy, strlen for trimming newlinesInput validationwhile loops reject out-of-range values and re-prompt until validFormatted outputprintf with width specifiers for aligned column tablesGrade logiccalculateGrade() function with chained if-else on float marksStatus logicAttendance threshold check inside printStudent() and searchStudent()

What I Learned Building This

How to model real-world data using structs in C
Designing a modular codebase where every function has one job
Safe string input in C using fgets instead of scanf for names
Building input validation that never trusts the user
Producing formatted console output that looks professional
Thinking about edge cases — empty database, invalid inputs, attendance vs marks independence


Planned Improvements

 File I/O — save and load student records from a .txt or .csv file
 Dynamic memory allocation with malloc to remove the fixed student limit
 Sort students by marks or roll number
 Edit and delete individual student records
 Port to C++ with classes and OOP design


Authors
Umar Habib Khan
BS Computer Engineering — COMSATS University Islamabad
Semester 2 — Programming Fundamentals (CSC103)

License
Open source for learning purposes.
If this helped you, leave a star — it costs nothing and means a lot.

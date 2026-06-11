# Research: sources/llvm-project/clang/test/SemaCXX/aggregate-init-cxx98.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/aggregate-init-cxx98.cpp`
Purpose: verifies C++98 handling of aggregate initialization when a user writes a C++11-only defaulted constructor. `A` remains the minimal subject, and `A a = {0};` exercises whether the type stops being treated as an aggregate. Integration role is language-mode diagnostics; study note: the test is mostly about extension warning behavior, not deep initialization rules.

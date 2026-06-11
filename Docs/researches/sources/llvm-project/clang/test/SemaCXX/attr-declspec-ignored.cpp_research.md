# Research: sources/llvm-project/clang/test/SemaCXX/attr-declspec-ignored.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-declspec-ignored.cpp`
Purpose: warns when GNU-style or `[[gnu::...]]` attributes appear before `class/struct/union/enum` keywords instead of after them, both at namespace and nested scope. Important coverage includes forward declarations and definitions with declarators. Integration role is misplaced-attribute diagnostics and recovery.

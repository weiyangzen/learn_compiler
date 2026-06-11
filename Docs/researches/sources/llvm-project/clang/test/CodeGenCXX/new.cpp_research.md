# Research: sources/llvm-project/clang/test/CodeGenCXX/new.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new.cpp`
Purpose: very broad baseline test for scalar/array new/delete codegen, placement new, nothrow new, zero/value init, class-specific allocators, builtin-vs-explicit operator calls, array cookies, warnings on mismatched delete, and several PR regressions. Important symbols span `t1`–`t13`, `Alloc`, namespaces `test15`, `PR10197`, `PR11523`, `PR11757`, `PR13380`, `N3664`, and `builtins`. Dependencies/integration: central coverage for generic C++ allocation codegen and builtin attribute assignment. Risks/study notes: this is the main “new expression cookbook”; many neighboring tests are focused slices of behavior first established here.

# Research: sources/llvm-project/clang/test/CodeGenCXX/msabi-preserve-none-cc.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-preserve-none-cc.cpp`
Purpose: tests MS mangling for `__preserve_none__` calling convention on free functions, function pointers, internal-linkage functions, namespaced functions, methods, and parameter types. Key symbols are `f`, pointer `p`, namespace `n::f`, `S::m`, and overloaded `f` taking such a function pointer. Dependencies/integration: Windows mangler only. Risks/study notes: small ABI spelling coverage test.

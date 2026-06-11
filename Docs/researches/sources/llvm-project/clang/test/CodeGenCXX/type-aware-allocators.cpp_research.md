# Research: sources/llvm-project/clang/test/CodeGenCXX/type-aware-allocators.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-allocators.cpp`
Comprehensive C++23/C++26 typed allocation/deallocation test covering free and member typed `operator new/delete`, aligned and sized variants, destroying delete, virtual destructors, inheritance, and default-argument participation in overload resolution. The run matrix toggles `-fsized-deallocation` and `-faligned-allocation`, and the checks inspect both normal delete paths and exceptional cleanup paths after failed construction. This is a key integration file for newer typed-allocation semantics.

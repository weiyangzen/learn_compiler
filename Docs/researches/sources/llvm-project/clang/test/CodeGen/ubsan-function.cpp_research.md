# Research: sources/llvm-project/clang/test/CodeGen/ubsan-function.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-function.cpp`
Purpose: full C++ function-sanitizer coverage, including ARM ptrmask, pointer authentication, and `[[clang::cfi_unchecked_callee]]` opt-out. Symbols `fun`, `caller`, `fun2`, `unchecked_t`, and `caller2` define the integration points; risk is sanitizer interaction with CFI/ptrauth and false positives on unchecked callees.

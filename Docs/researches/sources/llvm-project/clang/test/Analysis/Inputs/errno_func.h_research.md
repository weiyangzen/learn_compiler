# Research: sources/llvm-project/clang/test/Analysis/Inputs/errno_func.h

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/errno_func.h`
Purpose: system-header input that defines `errno` as a macro calling a function.  
Key symbols/deps: `#pragma clang system_header`, `int *__errno_location();`, `#define errno (*__errno_location())`; used to test analyzer handling of function-backed `errno`.

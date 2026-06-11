# Research: sources/llvm-project/llvm/include/llvm/ADT/STLFunctionalExtras.h

Source group: `group-006154-8c6923bab579`
Grouped report: `Docs/researches/groups/group-006154-8c6923bab579_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/STLFunctionalExtras.h`
Purpose: provides `llvm::function_ref`, a lightweight non-owning type-erased callable reference for parameter passing. The implementation stores a callback thunk plus an `intptr_t` pointing at the referenced callable, with SFINAE constraining construction to compatible callables and excluding accidental copy-construction from another `function_ref`.

Dependencies and integration: it builds on `STLForwardCompat.h` for `remove_cvref_t` and `Compiler.h` annotations such as `LLVM_GSL_POINTER` and `LLVM_LIFETIME_BOUND`; it is then reused by broader generic helpers such as `STLExtras.h`. Risks/study notes: lifetime is the main hazard because ownership is never transferred; storing a `function_ref` beyond the callee scope is unsafe, and equality only compares the stored callable address rather than callable semantics.

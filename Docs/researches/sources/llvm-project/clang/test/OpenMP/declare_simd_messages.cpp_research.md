# Research: sources/llvm-project/clang/test/OpenMP/declare_simd_messages.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_simd_messages.cpp`
- Purpose: diagnostics suite for malformed `declare simd` in C++.
- Important symbols/config: non-function targets, missing function declaration after pragma, invalid clause repetition, bad `simdlen`, `uniform`, `aligned`, `linear`, misuse of `this`, duplicate parameter appearance, invalid modifiers `uval/ref` on pointer/non-reference parameters.
- Dependencies: C++ sema, constant-expression checking, pragma attachment rules, verify harness.
- Integration role: defines parser and semantic error behavior for `declare simd`, especially around parameter references and clause exclusivity.
- Risks/study notes: many tests are deliberately stacked to confirm recovery behavior after syntax errors; helpful for understanding allowed parameter categories per clause.

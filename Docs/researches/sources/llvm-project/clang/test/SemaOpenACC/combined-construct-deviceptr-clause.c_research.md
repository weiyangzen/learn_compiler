# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-deviceptr-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-deviceptr-clause.c`
Purpose: C semantic validation for `deviceptr` on combined constructs. Important symbols/config: `struct S`, locals covering scalar, pointer, array, pointer-array, and member cases, plus a final invalid plain `loop` appertainment test. Dependencies/integration: exercises Sema rules that `deviceptr` accepts pointer variables or pointer members, rejects scalars/arrays/sub-arrays/address expressions, and is unavailable on standalone `loop`. Risks/study notes: distinguishes array-vs-element-vs-subarray diagnostics carefully; useful for understanding accepted lvalue forms.

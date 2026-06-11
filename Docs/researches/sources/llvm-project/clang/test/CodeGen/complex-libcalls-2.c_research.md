# Research: sources/llvm-project/clang/test/CodeGen/complex-libcalls-2.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-libcalls-2.c`
- Purpose: ensures `conj*` complex library calls are recognized as builtin-able and reduced to imaginary-part negation instead of emitting actual libcalls.
- Important symbols/configuration: prototypes `conjf`, `conj`, `conjl`; tests `test_conjf`, `test_conj`, `test_conjl`; run lines cover default and `-fmath-errno`.
- Dependencies/integration/risk/study notes: depends on builtin folding in CodeGen independent of errno mode; study note: unlike many complex functions, conjugation is purely structural and should compile to `fneg` on the imaginary lane.

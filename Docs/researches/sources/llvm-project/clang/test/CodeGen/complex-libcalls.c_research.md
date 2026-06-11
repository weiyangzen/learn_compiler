# Research: sources/llvm-project/clang/test/CodeGen/complex-libcalls.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-libcalls.c`
- Purpose: verifies declaration signatures and LLVM function attributes for a broad set of complex math library calls under normal mode and `-fmath-errno`.
- Important symbols/configuration: one sink function `foo(float f)` triggers declarations for `cabs*`, trig/hyperbolic/log/pow/proj families, plus checks that `cimag`, `creal`, and `conj` are handled without external calls; attribute groups distinguish `READNONE`, `NOT_READNONE`, and `WILLRETURN_NOT_READNONE`.
- Dependencies/integration/risk/study notes: tests integration between builtin classification, target ABI lowering for `float`/`double`/`long double complex`, and errno semantics; notable ABI detail is `long double complex` passed by `byval({ x86_fp80, x86_fp80 }) align 16`; risk is sensitivity to attribute policy changes.

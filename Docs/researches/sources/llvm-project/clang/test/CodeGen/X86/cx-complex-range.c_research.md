# Research: sources/llvm-project/clang/test/CodeGen/X86/cx-complex-range.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cx-complex-range.c`
Exercises x86 IR lowering for `_Complex _Float16` division/multiplication and a mixed-type expression `f1`, across `-complex-range=basic|improved|promoted|full`, `-ffast-math`, `-fno-cx-limited-range`, `-fno-cx-fortran-rules`, and Windows vs non-Windows triples. Key coverage is `divf16`, `mulf16`, and `f1`: `basic/promoted` use explicit algebra, `improved` uses magnitude-based guarded division via `llvm.fabs.*`, `full` falls back to libcalls (`__divsc3`, `__mulsc3`, `__divxc3`) plus NaN recovery/profile metadata, and fast-math variants verify `nnan/ninf/nsz/arcp/afn` propagation plus `nofpclass(nan inf)` annotations.

This integrates Clang complex-expression codegen with ABI-sensitive lowering: SysV returns `<2 x half>`, Windows coerces `_Complex _Float16` through `i32`, and `_Complex long double` becomes `x86_fp80` on non-Windows but double-based on x86 Windows. Main risks are brittle FileCheck patterns, target-specific ABI drift, and the fact that correctness is inferred from IR shape rather than executed numerics; study note: this file is the dense reference for how Clang chooses between inline formulas, guarded algorithms, and helper libcalls.

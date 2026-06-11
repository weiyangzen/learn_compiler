# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_dot.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_dot.c`
Purpose: verifies SVE2.3 dot-product ACLE wrappers with x2 forms, scalar-by-vector forms, and lane forms. It covers signed `sdot` and unsigned `udot`.

Important symbols/configuration: `ATTR` becomes `__arm_streaming` only under SME; `SVE_ACLE_FUNC` handles overloaded names. The RUN lines pipe through `opt -p mem2reg,instcombine,tailcallelim`, so checks target optimized IR: direct tail calls to `llvm.aarch64.sve.{s,u}dot.{x2,lane.x2}` and explicit scalar splats via `insertelement`/`shufflevector`.

Dependencies/integration: depends on `<arm_sve.h>` and on LLVM intrinsic naming for x2 tuple semantics. This is a frontend lowering test, not an instruction-selection or execution test.

Risks/study notes: lane immediates are fixed at `7`, so the file mainly proves immediate handling and overload routing. Scalar `_n_` forms are validated through splat construction, which is useful when studying how Clang expands scalar ACLE arguments before intrinsic calls.

# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-x86gprintrin.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-x86gprintrin.c`
Purpose: CodeGen test for mapping x86 BMI/BMI2 GPR intrinsics from `<x86gprintrin.h>` onto PowerPC IR expansions when `NO_WARN_X86_INTRINSICS` is enabled.

Important symbols/configuration: `test_bmiintrin`, `test_bmi2intrin`; runs cover ppc64/ppc64le on Linux, FreeBSD, AIX, plus a C++ syntax-only pass. Checks assert `available_externally` wrapper emission and specific IR patterns such as `llvm.cttz`, `llvm.ctpop`, `llvm.ctlz`, shifts, masks, and `llvm.ppc.bpermd`.

Dependencies: Clang intrinsic headers, LLVM IR intrinsics, PowerPC backend registration, `FileCheck`, `llvm-cxxfilt`.

Integration role: Guards Clang’s cross-target intrinsic compatibility layer, especially inline-header lowering for x86 bit-manipulation APIs on PPC.

Risks: Very pattern-sensitive; backend or header refactors can break checks without changing semantics. `_pext_u64` has separate constant/non-constant paths, so optimizer behavior or constant-folding changes are especially relevant.

Study notes: 32-bit helpers often delegate to 64-bit helpers via zext/trunc. Alias forms (`_blsi_u32` vs `__blsi_u32`) are explicitly tested as wrappers, not independent implementations.

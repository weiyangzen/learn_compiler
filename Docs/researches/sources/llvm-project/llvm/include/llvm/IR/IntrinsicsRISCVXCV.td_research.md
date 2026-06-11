# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXCV.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXCV.td`
- Purpose: CORE-V vendor-extension intrinsic definitions for scalar RISC-V operations.
- Important symbols/configuration: local helper classes group common shapes for bitmanip, ALU, and MAC families (`ScalarCoreVBitManipGprGprIntrinsic`, `ScalarCoreVMacGprGPRImmIntrinsic`, etc.); many defs differentiate plain GPR/GPR forms from immediate-bearing MAC forms via `ImmArg`.
- Dependencies: relies on core `DefaultAttrsIntrinsic`/`Intrinsic`; unlike the Andes/T-Head/SiFive vector files, it does not depend on `RISCVVIntrinsic` because the content here is scalar.
- Integration role: supplies vendor-specific IR entry points for CORE-V custom arithmetic/bit manipulation/load operations, with optimizer-visible speculatability and side-effect information.
- Risks: immediate-position encoding matters for instructions like `bitrev` and MAC `*N`/`*RN` variants. `int_riscv_cv_elw_elw` is marked `IntrReadMem`, `IntrArgMemOnly`, and `IntrHasSideEffects`, so reclassification would affect scheduling/licm legality.
- Study notes: the naming convention is systematic: `cv_bitmanip_*`, `cv_alu_*`, `cv_mac_*`, `cv_elw_elw`. The helper classes make it easy to audit which families are speculatable and which require immediates.

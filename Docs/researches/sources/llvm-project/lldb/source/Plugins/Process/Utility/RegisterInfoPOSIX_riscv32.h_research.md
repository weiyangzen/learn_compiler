# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_riscv32.h

## Purpose
This header declares the POSIX RISC-V32 register-info provider. It supports base GPRs and an optional floating-point register set.

## Important APIs/data structures
`RegisterInfoPOSIX_riscv32` defines register-set mask bits `eRegsetMaskDefault`, `eRegsetMaskFP`, and `eRegsetMaskAll`. `GPR` stores 32 32-bit entries where `gpr[0]` is PC rather than x0. `FPR` stores 32 32-bit FPRs plus `fcsr`. Public methods expose GPR/FPR sizes, register info, register counts, register sets, set counts, and set mapping. `IsFPPresent()` checks the flags.

## Control flow
Construction caches a static RISC-V32 register table and the caller-provided optional-register flags. Query methods are mostly static; set mapping uses register-number ranges.

## Dependencies
It depends on `RegisterInfoAndSetInterface.h`, `lldb/Target/RegisterContext.h`, `lldb/Utility/Flags.h`, LLDB private headers, and `map`.

## Integration points
Native RISC-V32 process code uses this provider to describe GPR/FPR layouts and determine whether FP data should be considered present.

## Risks
The comment that `gpr[0]` is PC, not x0, is critical; consumers assuming architectural x0 at index 0 will misread registers. The implementation exposes two sets even though FP presence is flag-driven, so caller behavior around absent FP support must be verified.

## Test/build signals
Tests should verify PC/x0 ordering, FP presence behavior, GPR/FPR sizes, and set membership for GPR and FPR ranges.

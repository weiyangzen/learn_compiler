# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_riscv64.h

## Purpose
This header declares the POSIX RISC-V64 register-info provider. It dynamically builds the active register table from base GPRs and optional FP registers.

## Important APIs/data structures
`RegisterInfoPOSIX_riscv64` defines `GPRegSet` and mask bits for default and FP sets. `GPR` stores 32 64-bit entries with PC at index 0. `FPR` stores 32 64-bit FPRs plus 32-bit `fcsr`. `VPR` is a placeholder for vector register state with unknown VLEN. Private vectors hold active `RegisterInfo` and `RegisterSet` records, set ranges, and backing FP register-number collections.

## Control flow
Construction calls `AddRegSetGP()` for all targets and conditionally `AddRegSetFP()` when flags request FP. Public queries return vector-backed table/set data and membership helpers.

## Dependencies
It depends on `RegisterInfoAndSetInterface.h`, `lldb/Target/RegisterContext.h`, `lldb/Utility/Flags.h`, LLDB private headers, and standard `map`.

## Integration points
RISC-V64 native contexts use this provider to present only the register sets supported by the target. Future vector support likely belongs near the `VPR` placeholder and dynamic table-building pattern.

## Risks
Returned pointers from vector-backed storage are valid only while the object is alive and vectors are not modified. `VPR` is not implemented as a real layout, so vector register support cannot be inferred from this header. PC-at-index-zero remains a key layout hazard.

## Test/build signals
Tests should verify GPR-only and GPR+FP construction, `IsFPReg()`, set ranges, register counts, and data pointer stability after construction.

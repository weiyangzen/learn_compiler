# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_loongarch64.h

## Purpose
This header declares the POSIX LoongArch64 register-info provider. It models GPR, FPR, LSX, and LASX register blocks and exposes them through `RegisterInfoAndSetInterface`.

## Important APIs/data structures
`RegisterInfoPOSIX_loongarch64` offers static helpers to get the register table and count for an `ArchSpec`. `RegSetKind` identifies GPR, FPR, LSX, and LASX sets. Layout structs include `GPR` with 32 registers plus `orig_a0`, `csr_era`, `csr_badv`, and reserved slots; `FPR` with 32 FPRs, FCC, and FCSR; `LSX` with 32 128-bit vector registers; and `LASX` with 32 256-bit vector registers.

## Control flow
Construction binds static table pointers and counts based on target architecture. Query methods return sizes, static table data, set counts, set pointers, and set membership.

## Dependencies
It depends on `RegisterInfoAndSetInterface.h`, `lldb/Target/RegisterContext.h`, LLDB private headers, and `map` though the current class state is simple.

## Integration points
The implementation includes `RegisterInfos_loongarch64.h`, which uses the layout structs and offset macros to emit the table. Native LoongArch64 process contexts use this provider for register enumeration and set-based register operations.

## Risks
The constructor accepts a `Flags` parameter, but the current implementation does not use it; future optional register sets would need explicit handling. LSX/LASX layouts are separate blocks, so vector register offsets depend on consistent struct sizes.

## Test/build signals
Tests should verify four register sets, register range-to-set mapping, and GPR/FPR size values. Build should catch any mismatch between enum names in `RegisterInfos_loongarch64.h` and this class.

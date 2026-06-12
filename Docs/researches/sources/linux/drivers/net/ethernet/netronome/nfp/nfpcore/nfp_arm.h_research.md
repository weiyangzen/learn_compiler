# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_arm.h

## Purpose
This header defines ARM-side NFP register spaces and bitfield helpers used to configure BARs and access ARM global control/status registers. It is a register description file rather than an implementation unit.

## Important APIs/Data Structures
Important constants include `NFP_ARM_GCSR_START`, `NFP_ARM_GCSR_SIZE`, BAR sizes/shifts, and register macros for bulk, expansion, explicit, MPCore, and PL310 control registers. Composite helpers such as `NFP_ARM_GCSR_EXPL2_CSR()`, `NFP_ARM_GCSR_EXPA_CSR()`, and `NFP_ARM_GCSR_BULK_CSR()` package register fields.

## Control Flow
No control flow is present. Callers assemble values using the macros, then perform MMIO or CPP writes through code in files such as `nfp_cppcore.c` or low-level PCIe support.

## Dependencies
The header assumes Linux size macros such as `SZ_64K` and `SZ_128K` are available through included context. It is consumed by `nfp_cppcore.c` for ARM GCSR model-related reads and by code that configures ARM BAR mappings.

## Integration Points
The definitions align the generic CPP layer with the hardware's ARM GCSR layout. They are especially important when translating CPP area or explicit access concepts into actual ARM-side BAR register fields.

## Risks
Incorrect bit positions or shifts would produce invalid hardware mappings. The macros are low-level and do not validate arguments, so callers must pass values already constrained to hardware-supported widths.

## Test/Build Signals
Build signals are mostly compile-time macro availability and type correctness. Runtime validation appears indirectly as failed model detection, failed BAR setup, or corrupted CPP accesses when register encodings are wrong.

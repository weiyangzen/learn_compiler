# Research: sources/linux/arch/arm/include/asm/hardware/cache-aurora-l2.h

## Purpose
AURORA shared L2 cache controller support

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_HARDWARE_AURORA_L2_H`, `AURORA_SYNC_REG`, `AURORA_RANGE_BASE_ADDR_REG`, `AURORA_FLUSH_PHY_ADDR_REG`, `AURORA_INVAL_RANGE_REG`, `AURORA_CLEAN_RANGE_REG`, `AURORA_FLUSH_RANGE_REG`, `AURORA_ACR_REPLACEMENT_OFFSET`, and 44 more.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__ASM_ARM_HARDWARE_AURORA_L2_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.

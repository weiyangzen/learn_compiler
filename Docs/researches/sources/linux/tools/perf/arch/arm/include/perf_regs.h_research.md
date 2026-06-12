# Research: sources/linux/tools/perf/arch/arm/include/perf_regs.h

## Purpose
Defines ARM perf register capture constants and the `perf_regs_load()` prototype for architecture tests.

## Important APIs/Data Structures
- Includes ARM UAPI perf register definitions.
- Declares `void perf_regs_load(u64 *regs);` implemented in assembly tests.
- Defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and `PERF_SAMPLE_REGS_ABI` for 32-bit ARM.

## Control Flow
The header supplies constants used by test code to allocate/fill register arrays and mark sample ABI.

## Dependencies
Depends on Linux types and `arch/arm/include/uapi/asm/perf_regs.h`.

## Integration Points
Used by ARM DWARF unwind tests and `regs_load.S`.

## Risks
Mask calculation assumes `PERF_REG_ARM_MAX` fits in a 64-bit shift. ABI must match the sample's register layout.

## Test/Build Signals
Successful ARM DWARF unwind test build links `perf_regs_load()` and uses the 32-bit ABI marker.

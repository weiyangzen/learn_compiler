# Research: sources/linux/tools/arch/powerpc/include/uapi/asm/perf_regs.h

## Purpose
This UAPI header defines PowerPC perf register indexes and masks for base interrupt registers and extended PMU registers.

## Important APIs/Data Structures
- `enum perf_event_powerpc_regs` lists GPRs R0-R31, NIP, MSR, ORIG_R3, CTR, LINK, XER, CCR, SOFTE, TRAP, DAR, DSISR, SIER, and MMCRA.
- Extended entries include MMCR0-MMCR3, SIER2, SIER3, PMC1-PMC6, SDAR, and SIAR.
- `PERF_REG_POWERPC_MAX` bounds the base interrupt register mask; `PERF_REG_EXTENDED_MAX` bounds the full extended set.
- `PERF_REG_PMU_MASK`, `PERF_REG_PMU_MASK_300`, and `PERF_REG_PMU_MASK_31` define supported PMU register masks for different CPU feature levels.

## Control Flow
There is no runtime flow. Consumers use enum values as bit positions and select masks based on CPU feature capabilities.

## Dependencies
The header is self-contained, but mask selection in consumers depends on PowerPC CPU feature detection.

## Integration Points
Perf register sampling and PMU-specific sample decoding use this header to validate requested register masks and parse records.

## Risks
Enum order and mask definitions are ABI. Extended masks intentionally exclude unsupported registers for some CPU levels, so consumers must not assume all extended enum entries are valid on every CPU.

## Test/Build Signals
Successful PowerPC perf builds, PMU register mask validation tests, and sample decoding on POWER architecture levels 3.00 and 3.1 are the relevant signals.

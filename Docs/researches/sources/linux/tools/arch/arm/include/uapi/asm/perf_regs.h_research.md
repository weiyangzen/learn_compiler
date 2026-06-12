# Research: sources/linux/tools/arch/arm/include/uapi/asm/perf_regs.h

## Purpose
This header defines the 32-bit ARM register indexes exposed through perf sample register ABI.

## Important APIs/Data Structures
`enum perf_event_arm_regs` enumerates `PERF_REG_ARM_R0` through `PERF_REG_ARM_PC`, plus `PERF_REG_ARM_MAX`. It includes general-purpose registers, stack pointer, link register, and program counter.

## Control Flow
There is no runtime flow; perf tooling uses the enum values to request and decode sampled register masks.

## Dependencies
It is self-contained and mirrors kernel UAPI for ARM perf registers.

## Integration Points
Perf and related tools include this header when decoding ARM `PERF_SAMPLE_REGS_USER` or building register masks.

## Risks
Enum order is ABI; reordering would break perf register decoding. It covers 32-bit ARM, not arm64.

## Test/Build Signals
Perf tools builds for ARM should compile and decode sampled register dumps with expected names/order.

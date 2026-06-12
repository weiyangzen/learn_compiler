# Research: sources/linux/tools/perf/arch/arm/util/unwind-libunwind.c

## Purpose
Maps libunwind ARM register numbers to perf ARM register IDs.

## Important APIs/Data Structures
- `libunwind__arch_reg_id(int regnum)` handles `UNW_ARM_R0` through `UNW_ARM_R15`, mapping frame pointer, stack pointer, link register, and PC to corresponding `PERF_REG_ARM_*` constants.

## Control Flow
The function switches on libunwind register ID and returns the perf register ID. Unknown registers log an error and return `-EINVAL`.

## Dependencies
Depends on libunwind, ARM perf register constants, perf unwind/debug headers, and errno values.

## Integration Points
Used by perf's libunwind integration when unwinding ARM samples.

## Risks
Mapping must match both libunwind and perf UAPI numbering. Missing VFP/extended registers may be intentional but would need extension if future unwind paths require them.

## Test/Build Signals
ARM libunwind-enabled builds compile this file. Invalid register requests print `unwind: invalid reg id`.

# Research: sources/linux/include/clocksource/timer-riscv.h

## Purpose
Declares the RISC-V clocksource multiplier/shift helper used for cycle-to-time conversion.

## Important APIs/Data Structures
Important macros/constants include `__TIMER_RISCV_H`. Important callable APIs include `riscv_cs_get_mult_shift`.

## Control Flow
Timer initialization code calls `riscv_cs_get_mult_shift()` to obtain precomputed conversion values for the RISC-V timebase.

## Dependencies
Direct includes are `linux/types.h`.

## Integration Points
Consumed by RISC-V timer and clocksource code.

## Risks
Incorrect multiplier or shift values cause time drift, bad scheduler accounting, and broken timeouts.

## Test/Build Signals
RISC-V boot, clocksource frequency reporting, and timekeeping drift tests validate this contract.

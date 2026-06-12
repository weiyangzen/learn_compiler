# Research: sources/linux/arch/mips/kernel/csrc-bcm1480.c

## Purpose
Implements a BCM1480 clocksource and sched_clock reader based on the ZBbus cycle counter.

## Important APIs/Data Structures
Important items are `bcm1480_hpt_read`, the exported `bcm1480_clocksource` structure, `sb1480_read_sched_clock`, and `sb1480_clocksource_init`.

## Control Flow
Initialization derives the ZBbus frequency from the system PLL divider register, registers the 64-bit free-running counter as a clocksource, and exposes the same counter to `sched_clock`.

## Dependencies
Depends on BCM1480/Sibyte MMIO register definitions, the clocksource and sched_clock frameworks, and raw MMIO access helpers.

## Integration Points
Integrated into BCM1480 platform timekeeping as the continuous counter feeding timekeeping core and scheduler timestamping.

## Risks
Frequency derivation depends on interpreting PLL configuration correctly. A wrong rate produces globally skewed timekeeping even though the counter itself increments fine.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CSRC_BCM1480`. Runtime evidence is monotonic timekeeping and stable sched_clock behavior on BCM1480 systems.

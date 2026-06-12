# Research: sources/linux/arch/mips/kernel/csrc-ioasic.c

## Purpose
Implements a DEC I/O ASIC clocksource by calibrating the ASIC free-running counter against the DS1287 periodic timer.

## Important APIs/Data Structures
Important functions are `dec_ioasic_hpt_read`, `dec_ioasic_read_sched_clock`, and `dec_ioasic_clocksource_init`, along with the `clocksource_dec` descriptor.

## Control Flow
Initialization waits for RTC periodic events, samples the ASIC counter over `HZ/8` ticks, computes the counter frequency from the elapsed counts, rejects zero-frequency early ASIC revisions, then registers both the clocksource and sched_clock reader.

## Dependencies
Depends on the DS1287 periodic tick interface, DEC IOASIC register accessors, and the generic clocksource/sched_clock infrastructure.

## Integration Points
Integrated into DEC MIPS systems where the I/O ASIC counter provides a better running clocksource after RTC-based calibration.

## Risks
Calibration assumes a functioning RTC periodic source and counter. If either is absent or unstable, the derived frequency is wrong or registration fails entirely.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CSRC_IOASIC`. Runtime signals include the boot-time printed I/O ASIC clock frequency and stable timekeeping on DEC systems.

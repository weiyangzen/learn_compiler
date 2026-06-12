# Research: sources/linux/arch/mips/kernel/csrc-r4k.c

## Purpose
Implements the generic MIPS R4K CP0 Count-based clocksource and optional sched_clock/VDSO support, including RDHWR usability checks and cpufreq-induced instability tracking.

## Important APIs/Data Structures
Important functions are `c0_hpt_read`, `rdhwr_count_usable`, `init_r4k_clocksource`, `r4k_read_sched_clock`, and the cpufreq notifier pieces, plus the `clocksource_mips` descriptor.

## Control Flow
Initialization verifies counter availability, sets a rating based on frequency, optionally enables VDSO use when RDHWR works, registers the clocksource, and, when appropriate, registers sched_clock. Under cpufreq configs a notifier marks the clocksource unstable after frequency changes.

## Dependencies
Depends on CP0 count accessors, the clocksource and sched_clock frameworks, optional cpufreq infrastructure, and timekeeping globals such as `mips_hpt_frequency`.

## Integration Points
Integrated as the standard timekeeping source on many MIPS systems and as the user-visible VDSO clock when the architecture and emulator/hardware behavior allow it.

## Risks
The file handles subtle edge cases such as broken QEMU RDHWR implementations and dynamic frequency changes. Getting those wrong yields misleading fast-path timestamps or globally unstable timekeeping.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CSRC_R4K`. Runtime evidence includes stable clocksource registration, correct VDSO selection, and informational logs when cpufreq forces instability marking.

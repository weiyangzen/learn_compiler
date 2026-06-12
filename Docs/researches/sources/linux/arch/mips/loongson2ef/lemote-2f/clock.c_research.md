# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/clock.c

## Purpose
- Exports the clock-modulation table and setter used for Loongson 2F CPU frequency changes.

## Important APIs/Data Structures
- `loongson2_clockmod_table[]` is a `cpufreq_frequency_table` indexed by duty-cycle encodings written into `LOONGSON_CHIPCFG`.
- `loongson2_cpu_set_rate()` validates the requested frequency against the table and rewrites the low three `CHIPCFG` bits.

## Control Flow
- The setter scans valid cpufreq entries, rejects unsupported targets with `-ENOTSUPP`, then patches the duty-cycle field in the chip configuration register.

## Dependencies
- Relies on the platform device registered by `common/platform.c` and the cpufreq core to fill table frequencies.

## Integration Points
- This file is the board-side hardware hook used by the Loongson 2 cpufreq driver to actually change speed.

## Risks
- It modulates clock duty rather than reprogramming a PLL, so user-visible frequency semantics may not match actual performance or power behavior exactly.

## Test/Build Signals
- A valid runtime signal is that cpufreq governors can switch among table entries without wedging the CPU or breaking the timer.

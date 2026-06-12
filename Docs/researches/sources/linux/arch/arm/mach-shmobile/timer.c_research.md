# Research: sources/linux/arch/arm/mach-shmobile/timer.c

## Purpose
This file implements early delay-loop calibration for mach-shmobile systems based on DT CPU clock frequencies. It establishes a conservative `preset_lpj` before more precise timer drivers take over.

## Important APIs/Data Structures
The main API is `shmobile_init_delay()`. Its relevant data are the CPU DT nodes, their `clock-frequency` properties, and the global `preset_lpj` variable from the ARM delay subsystem.

## Control Flow
The function iterates over all CPU nodes in the DT, tracks the maximum advertised core frequency, and if one is found computes `preset_lpj = max_freq / HZ` unless a preset value already exists. The chosen value is intentionally worst-case so short delays do not under-delay at lower operating frequencies.

## Dependencies
It depends on OF CPU-node iteration, `clock-frequency` properties in the DT, and the ARM delay infrastructure exposing `preset_lpj`. The comments also tie the math to the implementation of `__delay()` in ARM assembly.

## Integration Points
Many machine descriptors in this subset call `shmobile_init_delay()` as `.init_early`. It is the shared early-timer bridge until later code such as `timer_probe()` or `rcar_gen2_timer_init()` establishes full clocksource support.

## Risks
The value is intentionally approximate, so code must tolerate longer-than-requested early busy waits. Missing or incorrect CPU frequency properties can also leave `preset_lpj` unset or badly scaled.

## Test/Build Signals
Build signals include successful linkage with OF and delay infrastructure. Runtime signals are sane early boot delays and the absence of gross under-delay issues before full timer initialization completes.

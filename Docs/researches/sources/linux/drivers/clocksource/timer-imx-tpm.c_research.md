# Research: sources/linux/drivers/clocksource/timer-imx-tpm.c

## Purpose
This driver uses the i.MX TPM block as both a free-running clocksource/sched_clock and a oneshot clockevent, adapting behavior to either 16-bit or 32-bit counter width.

## Important APIs/Data Structures
State is mostly global: `counter_width`, `timer_base`, and a static `timer_of to_tpm`. Framework integration uses `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`tpm_timer_init()` enables the IPG clock, initializes `timer_of`, discovers the counter width from `TPM_PARAM`, resets the block into free-running mode, configures divider/prescaler, registers the clockevent, and then registers the clocksource. `tpm_set_next_event()` writes a compare value and returns `-ETIME` if bus latency already consumed the requested delta.

## Dependencies
The driver needs named clocks (`ipg` and `per`), MMIO access through `timer_of`, and ARM delay-timer support when enabled.

## Integration Points
It binds to `"fsl,imx7ulp-tpm"` and supplies both generic timekeeping and event delivery from a single TPM instance.

## Risks
The implementation explicitly documents possible fabric-contention delays, so very small deadlines can be missed and reported as `-ETIME`. Counter-width-dependent divider choices also make the effective rate easy to misread if the hardware description is wrong.

## Test/Build Signals
Build signals include successful `TIMER_OF_DECLARE` linkage and ARM-only delay-timer code paths. Runtime signals are correct width detection, successful compare interrupts, and a clocksource rate equal to `timer_of_rate() >> 3`.

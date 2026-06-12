# Research: sources/linux/drivers/clocksource/timer-qcom.c

## Purpose
This driver uses Qualcomm DGT hardware as a free-running clocksource/sched_clock/delay source and GPT hardware as the clockevent source, with optional per-CPU PPI delivery.

## Important APIs/Data Structures
Global pointers track `event_base`, `source_base`, optional `sts_base`, and a percpu `clock_event_device` allocation in `msm_evt`. Key APIs include `clocksource_register_hz()`, `sched_clock_register()`, `register_current_timer_delay()`, `request_percpu_irq()`, `request_irq()`, `cpuhp_setup_state()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`msm_dt_timer_init()` maps the event block and a CPU0 DGT view, parses the event IRQ, applies the DGT divide-by-four setting, and calls `msm_timer_init()`. That function allocates per-CPU event devices, optionally requests a percpu IRQ, installs CPU hotplug callbacks, enables the source timer, registers the clocksource, and registers sched_clock/delay timing.

## Dependencies
The file depends on OF MMIO/IRQ parsing, CPU hotplug, optional PPI support via `cpu-offset`, and the generic timer frameworks.

## Integration Points
It binds to `"qcom,kpss-timer"` and `"qcom,scss-timer"`, and it changes behavior depending on whether the DT exposes per-CPU timer windows via `cpu-offset`.

## Risks
The implementation uses CPU0's DGT as the global clocksource even when clockevents are per-CPU, so mapping and rate assumptions must hold system-wide. Event programming also busy-waits on a pending-clear status bit when `sts_base` exists, which can become a latency hotspot.

## Test/Build Signals
Runtime signals are successful clocksource registration at `freq/4`, hotplug-based per-CPU event bring-up, and working delay-timer registration from the DGT source.

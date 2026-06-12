# Research: sources/linux/drivers/clocksource/timer-riscv.c

## Purpose
This architecture driver exposes the per-hart RISC-V timer as the primary 64-bit clocksource/sched_clock and as a per-CPU oneshot clockevent, using either the SSTC CSR path or the SBI timer call path.

## Important APIs/Data Structures
Global state includes the static key `riscv_sstc_available`, `riscv_timer_cannot_wake_cpu`, a global mapped timer IRQ, and a percpu `clock_event_device`. Main APIs are `clocksource_register_hz()`, `sched_clock_register()`, `request_percpu_irq()`, `cpuhp_setup_state()`, `irq_create_mapping()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`riscv_timer_init_dt()` validates that initialization is running on the boot CPU, reads optional wakeup capability from the `"riscv,timer"` node, and calls `riscv_timer_init_common()`. The common path maps the timer interrupt, registers the clocksource and sched_clock, requests the percpu IRQ, optionally enables SSTC, and installs CPU hotplug callbacks that configure each hart's clockevent on bring-up.

## Dependencies
The file depends on RISC-V arch helpers (`get_cycles64()`, SBI, CSR access, hart/CPU mapping), IRQ domain support, CPU hotplug, and generic timekeeping.

## Integration Points
It binds to `"riscv"` in DT and also exposes an ACPI initialization path via RHCT when ACPI is enabled.

## Risks
The implementation assumes all hart timers are synchronized within one tick, which is good enough for cross-CPU monotonicity but not mathematically strict. Event delivery also diverges between SBI and SSTC, so platform firmware or CSR support must match the kernel's capability detection.

## Test/Build Signals
Signals include successful timer IRQ mapping, optional log output announcing SSTC availability, clocksource registration at `riscv_timebase`, and CPU hotplug state setup for per-hart event devices.

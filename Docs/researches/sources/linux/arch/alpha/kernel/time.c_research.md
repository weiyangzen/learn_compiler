# Research: sources/linux/arch/alpha/kernel/time.c

## Purpose
Implements Alpha timekeeping initialization and low-level timer integration. It covers RTC-backed periodic clock events, QEMU virtual time, RPCC clocksource registration, CPU cycle calibration, and SMP secondary-clockevent setup.

## Important APIs/Data Structures
- Global state: `DEFINE_SPINLOCK(rtc_lock)`, `unsigned long est_cycle_freq`, per-CPU `irq_work_pending`, per-CPU `struct clock_event_device cpu_ce`.
- IRQ/time entry points: `arch_irq_work_raise`, `rtc_timer_interrupt`, `qemu_timer_interrupt`.
- Clockevent helpers: `rtc_ce_set_next_event`, `init_rtc_clockevent`, `qemu_ce_shutdown`, `qemu_ce_set_next_event`, `init_qemu_clockevent`, `init_clockevent`.
- Clocksource helpers: `qemu_cs_read`, `read_rpcc`, `clocksource_rpcc`.
- Calibration/init: `common_init_rtc`, `validate_cc_value`, `calibrate_cc_with_pit`, `rpcc_after_update_in_progress`, `time_init`.

## Control Flow
`time_init` is the main orchestrator. On QEMU it registers the virtual clocksource, installs the one-shot QEMU clockevent, and wires `qemu_timer_interrupt`. Otherwise it calibrates `est_cycle_freq` using the PIT and, if needed, RTC update boundaries, validates the result against CPU-family bounds, optionally registers the RPCC clocksource for single-CPU non-WTINT systems, then invokes `alpha_mv.init_rtc()` and configures a periodic RTC-backed clockevent. Timer interrupts run the active event handler and, for RTC mode, also drain pending `irq_work`.

## Dependencies
- Generic Linux timekeeping, clocksource, clockevent, IRQ work, RTC CMOS, PIT, and interrupt APIs.
- Alpha-specific globals and helpers: `hwrpb`, `alpha_mv`, `alpha_using_qemu`, `qemu_get_vmtime`, `qemu_set_alarm_abs`, `qemu_set_alarm_rel`, `init_rtc_irq`.
- Hardware I/O via CMOS and legacy PIT ports.

## Integration Points
- `alpha_mv.init_rtc()` lets board files choose the RTC/timer programming strategy.
- Exported `rtc_lock` is shared with RTC/CMOS code.
- Generic clocksource/clockevent frameworks consume the registered devices.
- SMP secondary CPUs call `init_clockevent`.

## Risks
- The file carries multiple timer models with firmware and topology restrictions; unsupported combinations can silently fall back to poor timing quality.
- RPCC use is explicitly unsafe with WTINT or unsynchronized SMP counters, so accidental enablement would corrupt timekeeping.
- Calibration relies on old hardware mechanisms and heuristic validation bounds; unusual CPUs or broken firmware can still defeat estimation.

## Test/Build Signals
- Build success requires Alpha timer backends and optional QEMU hooks.
- Runtime signals are sane `cycle_freq`, stable clocksource registration, working periodic or one-shot timer interrupts, and correct `irq_work` execution.

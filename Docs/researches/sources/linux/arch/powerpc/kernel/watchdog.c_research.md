# Research: sources/linux/arch/powerpc/kernel/watchdog.c

## Purpose
This file implements the PowerPC hard-lockup watchdog. It combines a per-CPU heartbeat timer, a local soft-NMI checker, and an SMP cross-checker to detect CPUs that stop servicing interrupts or timers.

## Important APIs/Data Structures
- Global state includes `wd_cpus_enabled`, `wd_smp_cpus_pending`, `wd_smp_cpus_stuck`, timeout values in timebase ticks, and reporting/lock flags.
- Per-CPU state includes `wd_hrtimer` and `wd_timer_tb`.
- Core routines are `watchdog_timer_interrupt()`, `soft_nmi_interrupt()`, `watchdog_smp_panic()`, `wd_smp_clear_cpu_pending()`, `start_watchdog()`, and `stop_watchdog()`.
- Public interfaces include `arch_touch_nmi_watchdog()`, `watchdog_hardlockup_start()`, `watchdog_hardlockup_stop()`, and `watchdog_hardlockup_probe()`.

## Control Flow
Each enabled CPU runs an hrtimer heartbeat that refreshes its timestamp and clears its pending bit. If the pending set drains fully, the last CPU resets the global SMP heartbeat window. The local soft-NMI path checks whether the current CPU has exceeded the panic timeout since its last heartbeat; the SMP path checks whether some other CPUs remain pending beyond the SMP timeout. Reporting is serialized with a custom lock so only one CPU emits diagnostics or triggers panic/backtrace logic at a time.

## Dependencies
- Core watchdog/NMI infrastructure, CPU hotplug, hrtimers, timebase helpers, console flushing, and optional pseries timeout tuning.
- PowerPC-specific interrupt masking, NMI IPI delivery, PACA/IRQ state, and low-level backtrace helpers.

## Integration Points
- Hooks into generic watchdog setup through `watchdog_hardlockup_probe()`.
- Uses `smp_send_nmi_ipi()` or all-CPU backtrace helpers to extract stuck-CPU state.
- Interacts with console flushing because NMI-context printk output may otherwise remain deferred.

## Risks
- Concurrency is subtle: the pending-mask lockless fast path, soft-NMI context, and CPU hotplug interactions rely on carefully placed barriers.
- False positives are possible if timeout math or pending-mask reset logic regresses.
- This code runs in severe failure contexts, so added locking or allocations are risky.

## Test/Build Signals
- Runtime-oriented subsystem with cpuhp registration and exported watchdog touch helper.
- Validation requires lockup injection, NMI/backtrace behavior checks, and CPU hotplug/start-stop exercises.

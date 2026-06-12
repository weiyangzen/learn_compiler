# Research: sources/linux/arch/powerpc/kernel/time.c

## Purpose
Centralizes PowerPC timekeeping: timebase-to-nanosecond conversion, virtual CPU accounting, delay loops, decrementer clockevent/IRQ handling, persistent clock access, and boot-time timebase calibration.

## Important APIs/data structures
- Clocksource/clockevent state:
  `clocksource_timebase`, `decrementer_clockevent`, per-CPU `decrementers_next_tb`, per-CPU `decrementers`.
- Timebase globals:
  `tb_ticks_per_jiffy`, `tb_ticks_per_usec`, `tb_ticks_per_sec`, `tb_to_ns_scale`, `tb_to_ns_shift`, `boot_tb`, `decrementer_max`.
- Virtual accounting:
  `vtime_account_kernel()`, `vtime_account_idle()`, `vtime_account_softirq()`, `vtime_account_hardirq()`, `vtime_flush()`, `vtime_task_switch()`.
- Delay/time APIs:
  `__delay()`, `udelay()`, `tb_to_ns()`, `sched_clock()`, `running_clock()`.
- IRQ/timer APIs:
  `arch_irq_work_raise()`, `timer_interrupt()`, `timer_broadcast_interrupt()`, `arch_suspend_disable_irqs()`, `arch_suspend_enable_irqs()`.
- Boot/init:
  `generic_calibrate_decr()`, `time_init()`, `secondary_cpu_time_init()`, `calibrate_delay()`.

## Control flow
- Boot path:
  `time_init()` calibrates processor and timebase frequencies, computes fixed-point TB-to-ns scale, records `boot_tb`, updates VDSO/systemcfg timebase data, initializes decrementer limits, starts the decrementer, registers the timebase clocksource and per-CPU clockevent, then enables sched-clock IRQ time and clock providers.
- Runtime tick path:
  `timer_interrupt()` handles decrementer interrupts, drains pending irq_work, compares current TB against the next programmed TB, dispatches the clockevent handler if due, otherwise rearms the decrementer, and updates IRQ stats.
- Virtual accounting path:
  `vtime_delta*()` read TB/SPURR/PURR, subtract stolen time where applicable, and accumulate user/system/guest/idle/irq scaled counters until `vtime_flush()` converts them to nanoseconds.
- Delay path:
  `__delay()` spins on the TB unless `tb_invalid` indicates the TB has stopped.

## Dependencies
- PowerPC timebase/decrementer instructions and firmware/device-tree frequency properties.
- Generic clocksource/clockevent, irq_work, sched_clock, RTC, VDSO, and virtual accounting frameworks.
- Optional pseries SPLPAR and KVM host-decrementer support.

## Integration points
- Fundamental architecture time provider for the entire kernel.
- Exports timing data to VDSO, systemcfg, KVM, delay loops, and scheduler accounting.
- Interacts with suspend through custom IRQ disable/enable hooks and with SMP through secondary CPU initialization.

## Risks
- Assumes synchronized and continuously running timebases across CPUs; the file comments explicitly call this out.
- Mixed handling of TB, PURR, SPURR, and stolen time is subtle and platform-dependent.
- Timer interrupt logic must correctly balance hard IRQ enabling, watchdog friendliness, and local decrementer reprogramming.

## Test/build signals
- Build signals:
  many feature branches for `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, `CONFIG_IRQ_WORK`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`, `CONFIG_SUSPEND`, `CONFIG_PPC_PSERIES`, `CONFIG_RTC_DRV_GENERIC`, and PPC32 vs PPC64.
- Runtime signals:
  boot logs print calibrated TB/CPU frequency, decrementer width, and clocksource registration data.
- Useful validation:
  monotonic sched_clock, timer interrupt delivery, irq_work wakeups, suspend/resume, RTC access, secondary CPU time init, and virtual accounting on bare metal and shared-processor LPARs.

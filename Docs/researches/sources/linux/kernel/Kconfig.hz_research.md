# Research: sources/linux/kernel/Kconfig.hz

## Purpose

`Kconfig.hz` defines the kernel timer interrupt frequency choices and maps the selected choice to the integer `HZ` value. It also enables scheduler high-resolution tick support when high-resolution timers are available.

## Important APIs and Data Structures

- The `choice "Timer frequency"` offers `HZ_100`, `HZ_250`, `HZ_300`, and `HZ_1000`, defaulting to `HZ_250`.
- `config HZ` is an integer defaulting to 100, 250, 300, or 1000 based on the selected option.
- `config SCHED_HRTICK` is `def_bool HIGH_RES_TIMERS`.

## Control Flow

Kconfig choice resolution selects exactly one frequency. The selected option drives `CONFIG_HZ`, which affects scheduler ticks, timer conversions, jiffy-based accounting, and other code that uses `HZ`.

## Dependencies

The timer frequency options have no explicit dependencies in this file. `SCHED_HRTICK` depends indirectly on `HIGH_RES_TIMERS` through its default expression.

## Integration Points

`CONFIG_HZ` is consumed throughout timekeeping, scheduler, accounting, timeout, and jiffy conversion code. The accounting code in `acct.c`, for example, uses `HZ` when computing accounting timeout intervals. `SCHED_HRTICK` integrates with scheduler code that uses high-resolution timers for finer scheduling ticks.

## Risks

Changing `HZ` shifts timer granularity and interrupt rate. Lower values may reduce overhead but hurt responsiveness; higher values may increase interrupt load, especially on SMP systems. The `HZ_300` option exists for multimedia frame-rate divisibility, so changing defaults can affect timing-sensitive workloads.

## Test and Build Signals

Build signals are generated `CONFIG_HZ_*`, `CONFIG_HZ`, and `CONFIG_SCHED_HRTICK` values. Runtime signals include timer interrupt rate, scheduler latency, multimedia timing behavior, and absence of jiffy conversion regressions.

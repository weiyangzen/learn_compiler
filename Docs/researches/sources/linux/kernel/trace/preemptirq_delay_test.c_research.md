# Research: sources/linux/kernel/trace/preemptirq_delay_test.c

## Purpose
`preemptirq_delay_test.c` is a small loadable kernel test module for latency tracers. It deliberately holds either interrupts disabled, preemption disabled, or both in alternation for a configurable microsecond interval so irqsoff/preemptoff latency tracers can observe predictable stalls and collect distinct call stacks.

## Important APIs/Data Structures
- Module parameters: `delay`, `test_mode`, `burst_size`, and `cpu_affinity` control stall duration, IRQ/preempt mode, number of generated call paths, and optional CPU pinning.
- `busy_wait()` spins on `trace_clock_local()` until the configured duration elapses or the kthread is asked to stop.
- `irqoff_test()` wraps `busy_wait()` in `local_irq_save()`/`local_irq_restore()`.
- `preemptoff_test()` wraps `busy_wait()` in `preempt_disable()`/`preempt_enable()`.
- `DECLARE_TESTFN()` creates ten wrapper functions so tracer output can show different backtraces.
- `/sys/kernel/preemptirq_delay_test/trigger` runs the test on demand through `trigger_store()`.

## Control Flow
Module initialization runs one test immediately, then creates a sysfs kobject and write-only `trigger` attribute. A trigger call starts `preemptirq_delay_run()` through `kthread_run()`, waits for the worker to complete the requested burst, and then stops the thread.

The worker optionally allocates a CPU mask and sets affinity to `cpu_affinity`. It clamps `burst_size` to the ten generated test functions, invokes each selected wrapper, completes the `done` completion, then sleeps interruptibly until `kthread_stop()` is called. Each wrapper calls `execute_preemptirqtest()`, which dispatches to IRQ-off, preempt-off, or alternating behavior based on `test_mode`.

## Dependencies
- Kernel threading, completions, cpumasks, sysfs/kobject, module parameters, and printk helpers.
- `trace_clock_local()` from tracing clock infrastructure for high-resolution busy-wait timing.
- Low-level interrupt and preemption APIs, especially `local_irq_save()`, `local_irq_restore()`, `preempt_disable()`, and `preempt_enable()`.

## Integration Points
- Integrates with the kernel module loader through `module_init()` and `module_exit()`.
- Exposes a sysfs trigger below `kernel_kobj`, allowing tests after module load without reloading.
- Produces the exact conditions consumed by latency tracers in the tracing subsystem.
- Optional affinity lets tests target a specific CPU's tracer buffer and scheduler context.

## Risks
- The test intentionally stalls CPU execution; large `delay` or `burst_size` values can harm system responsiveness.
- `test_mode` values other than `irq`, `preempt`, or `alternate` silently do nothing inside the wrappers.
- Invalid `cpu_affinity` may cause `set_cpus_allowed_ptr()` to fail and only logs an error.
- The busy wait uses local trace clock deltas and assumes the clock source is suitable for the requested delay.

## Test/Build Signals
- Successful module load should run the initial test and create `/sys/kernel/preemptirq_delay_test/trigger`.
- Writing to `trigger` should return the write count unless `kthread_run()` or allocation fails.
- Latency tracers should report IRQ-off or preempt-off sections near `delay` microseconds with call stacks through one of the generated wrapper functions.
- Build depends on module, tracing clock, kthread, sysfs, and preemption/IRQ APIs being available in the kernel configuration.

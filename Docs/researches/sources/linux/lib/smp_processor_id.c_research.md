# Research: sources/linux/lib/smp_processor_id.c

## Purpose
`smp_processor_id.c` implements debug checks for using CPU-local APIs in preemptible contexts. Under debug preemption configurations, it reports misuse of `smp_processor_id()` and `__this_cpu_*` operations when migration or preemption could make the CPU identity unstable.

## Important APIs/Data Structures
- `check_preemption_disabled()` is the shared checker.
- `debug_smp_processor_id()` reports misuse of `smp_processor_id()`.
- `__this_cpu_preempt_check()` reports misuse of `__this_cpu_` operations.
- It inspects `preempt_count()`, IRQ state, per-cpu thread state, `current->migration_disabled`, and `system_state`.

## Control Flow
The checker first reads `raw_smp_processor_id()` and then permits several valid cases: preemption disabled, IRQs disabled, percpu kernel thread, migration disabled, or early boot before scheduling. If none apply, it disables preemption without tracing, enters an instrumentation-safe section, rate-limits the warning, prints the caller and stack, then restores state and returns the CPU number.

## Dependencies
The file depends on scheduler state, preemption counters, IRQ state helpers, printk rate limiting, stack dumping, kprobes/noinstr annotations, and export infrastructure.

## Integration Points
The exported functions are used by debug versions of CPU-local accessors. They are intentionally low-level and marked `noinstr` because they can run in contexts where tracing/instrumentation recursion must be avoided.

## Risks
The function is diagnostic, so false positives are disruptive but safer than silent CPU-local misuse. It must avoid recursion through printk and instrumentation, which is why the `preempt_disable_notrace()` and `instrumentation_begin/end()` boundaries are important. Returning the raw CPU even after warning preserves caller behavior while exposing the bug.

## Test/Build Signals
Build coverage depends on debug preemption instrumentation being enabled. Runtime signals are warning messages like `BUG: using smp_processor_id() in preemptible ...` with caller and stack trace. There is no dedicated test in this subset.

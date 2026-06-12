# Research: sources/linux/kernel/kcsan/core.c

## Purpose
`kcsan/core.c` is the main KCSAN runtime. It samples instrumented memory accesses, sets and consumes watchpoints, classifies atomic/scoped/reordered accesses, reports races, and implements the compiler-emitted TSAN instrumentation entry points.

## Important APIs/Data Structures
- Global module parameters configure early enablement, delay, skip interval, interrupt watching, and weak-memory behavior.
- `watchpoints[]` is an atomic encoded watchpoint table sized by `CONFIG_KCSAN_NUM_WATCHPOINTS` plus adjacent slots.
- Per-CPU `kcsan_skip` and `kcsan_rand_state` drive sampling and randomized delays.
- `struct kcsan_ctx` state is taken from current task or per-CPU interrupt context.
- `find_watchpoint()`, `insert_watchpoint()`, `try_consume_watchpoint()`, and `remove_watchpoint()` manipulate encoded watchpoints.
- Exported control helpers include `kcsan_disable_current()`, atomic-region helpers, access masks, scoped-access helpers, and `__kcsan_check_access()`.
- TSAN hooks include `__tsan_read*`, `__tsan_write*`, volatile variants, function entry/exit, atomic builtin wrappers, barrier signal-fence handling, and memory helper wrappers.

## Control Flow
Every instrumented access reaches `check_access()`. The fast path ignores zero-sized accesses, scans for a matching conflicting watchpoint, and either reports a found watchpoint or decides whether this access should be sampled. Sampling is skipped for atomic contexts and for the per-CPU skip counter until it expires.

On the slow path, `kcsan_setup_watchpoint()` validates enablement and encodability, inserts a watchpoint, reads the old value when possible, delays to widen the race window, checks for a consumed watchpoint or value change, reports known-origin or unknown-origin races, removes the watchpoint, updates counters, and records possible weak-memory reorder state. `kcsan_found_watchpoint()` consumes another thread's watchpoint and supplies the racing access information to `report.c`.

Initialization seeds per-CPU random state and may enable KCSAN early. The bottom half of the file exposes compiler ABI wrappers so plain, volatile, atomic, barrier, function-scope, memcpy, memset, and memmove instrumentation all flow into the same access checker.

## Dependencies
- Internal headers `encoding.h`, `kcsan.h`, and `permissive.h`.
- Compiler TSAN instrumentation ABI and kernel KCSAN public macros.
- Atomic operations, per-CPU state, user access save/restore, IRQ trace state, preemption/interrupt context, and optional weak-memory config.
- Reporting functions from `report.c` and counters from `debugfs.c`.

## Integration Points
- Called implicitly from compiler instrumentation in KCSAN-instrumented translation units.
- Exported helpers support kernel annotations such as scoped assertions, atomic sections, and access masks.
- `kcsan_init()` is invoked by broader kernel init code to enable runtime behavior and log strict/non-strict mode.
- Report generation integrates with `kcsan_report_*()` and debugfs counters/filtering.

## Risks
- The fast path is entered for almost every instrumented memory access; extra branches, locks, or dereferences can severely affect kernel performance.
- Incorrect atomic classification can hide real races or generate false positives.
- Watchpoint encoding intentionally loses high address bits; `report.c` must filter false positives by full address comparison.
- Weak-memory reordering state is shared with interrupt contexts and must be guarded carefully.
- Unbalanced disable/enable or atomic begin/end calls can suppress KCSAN or trigger warnings.

## Test/Build Signals
- `kcsan/selftest.c` validates encoding, matching, and barrier instrumentation at boot.
- `kcsan/kcsan_test.c` validates report behavior, atomics, scoped assertions, and weak-memory barriers through KUnit.
- Debugfs counters show used/setup watchpoints, races, report races, unknown-origin races, unencodable accesses, and encoding false positives.
- Build safety depends on the Makefile disabling recursive sanitizer and ftrace instrumentation for this runtime.

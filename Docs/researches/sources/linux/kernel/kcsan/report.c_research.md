# Research: sources/linux/kernel/kcsan/report.c

## Purpose
`kcsan/report.c` serializes and formats KCSAN race reports. It coordinates information from the racing thread and the watchpoint-owning thread, filters/rate-limits reports, prints stack traces and value changes, and handles unknown-origin races.

## Important APIs/Data Structures
- `struct access_info` describes one access: pointer, size, access type, task PID, CPU, and optional scoped-access IP.
- `struct other_info other_infos[]` stores producer-thread access data and stack traces, indexed by watchpoint slot.
- `struct report_time report_times[]` tracks recent frame pairs for rate limiting.
- `report_lock` serializes report generation and access to shared producer data.
- Public entry points are `kcsan_report_set_info()`, `kcsan_report_known_origin()`, and `kcsan_report_unknown_origin()`.
- Helper functions classify access strings, skip KCSAN runtime frames, replace scoped-access frames, compare symbol strings, and print verbose lock/IRQ state.

## Control Flow
When a thread consumes another thread's watchpoint, `kcsan_report_set_info()` stores its access and stack trace in the per-watchpoint `other_infos` slot. The watchpoint owner later calls `kcsan_report_known_origin()`, waits for that slot to become valid, verifies full address overlap to reject encoded false positives, applies value-change and debugfs filters, rate-limits by top frames, prints the report, and releases the slot.

For unknown-origin races, `kcsan_report_unknown_origin()` directly prints a one-sided report under `report_lock`. All report paths temporarily disable KCSAN for the current task and turn lockdep off around printing to reduce recursion/deadlock hazards in scheduler-sensitive paths.

## Dependencies
- Kallsyms for symbol-size lookup, function-start filtering, and `%pS` formatting.
- Stacktrace capture/printing, lockdep/IRQ trace printing, printk, jiffies, and panic-on-warn handling.
- Internal KCSAN encoding helpers and debugfs filter function.
- Runtime delay parameters for bounded waiting in verbose producer handoff.

## Integration Points
- Called by `core.c` after watchpoint consumption or value-change detection.
- Reads debugfs filter decisions through `kcsan_skip_report_debugfs()`.
- Report text is consumed by humans and by `kcsan_test.c` through the console tracepoint.
- `check_panic_on_warn("KCSAN")` integrates with panic-on-warn policy.

## Risks
- Report formatting is part of KCSAN's practical test surface; changes can break KUnit report matching.
- Producer/consumer coordination uses busy waiting and raw spinlocks to avoid allocator/scheduler deadlocks; mistakes can deadlock or lose reports.
- Rate limiting uses a fixed-size table, so excessive unique races can evict recent entries.
- Kallsyms lookup failure can produce misleading stack replacement warnings.
- Encoding collisions are possible; full address verification must remain before printing known-origin reports.

## Test/Build Signals
- KCSAN KUnit tests assert titles and access lines for many report types.
- Debugfs counters track report races and encoding false positives.
- Runtime reports start with `BUG: KCSAN:` and include stack traces, optional value changes, and the sanitizer footer.

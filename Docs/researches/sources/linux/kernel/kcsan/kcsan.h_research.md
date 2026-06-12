# Research: sources/linux/kernel/kcsan/kcsan.h

## Purpose
`kcsan/kcsan.h` is the private header tying KCSAN core, debugfs, and report generation together.

## Important APIs/Data Structures
- `KCSAN_CHECK_ADJACENT` and `NUM_SLOTS` define how many neighboring watchpoint slots are checked.
- `kcsan_udelay_task`, `kcsan_udelay_interrupt`, and `kcsan_enabled` are global runtime controls.
- `enum kcsan_counter_id` defines debugfs/reporting counters.
- `enum kcsan_value_change` classifies whether a value change was observed or required.
- Reporting interfaces include `kcsan_report_set_info()`, `kcsan_report_known_origin()`, and `kcsan_report_unknown_origin()`.
- `kcsan_skip_report_debugfs()` lets reporting consult debugfs filters.

## Control Flow
The header has no runtime control flow. It defines shared constants, extern state, and function contracts used across KCSAN translation units.

## Dependencies
- Public KCSAN declarations from `linux/kcsan.h`.
- Task and atomic types from `linux/sched.h` and `linux/atomic.h`.

## Integration Points
- `core.c` reads runtime controls, increments counters, and calls report functions.
- `debugfs.c` defines counters and report filter logic declared here.
- `report.c` consumes `enum kcsan_value_change`, updates counters, and calls debugfs filter logic.
- `encoding.h` uses slot constants from this header.

## Risks
- Counter enum changes must stay synchronized with `counter_names[]` in `debugfs.c`.
- Reporting function contracts are timing-sensitive because one racing thread may block while another consumes `other_info`.
- Slot-count changes affect watchpoint table sizing and false-negative/false-positive tradeoffs.

## Test/Build Signals
- Static asserts in `debugfs.c` and slot checks in `core.c` catch some drift.
- KCSAN KUnit and boot selftests exercise the interfaces declared here through core/report paths.

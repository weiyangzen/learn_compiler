# Research: sources/linux/kernel/kcsan/permissive.h

## Purpose
`kcsan/permissive.h` isolates optional KCSAN rules that suppress common classes of data-race reports when `CONFIG_KCSAN_PERMISSIVE` is enabled.

## Important APIs/Data Structures
- `kcsan_ignore_address()` suppresses reports for specific addresses, currently `current->flags`.
- `kcsan_ignore_data_race()` suppresses selected plain-read races based on size, access type, and observed value-change bit pattern.

## Control Flow
If permissive mode is disabled, both helpers return false. In permissive mode, address filtering ignores data-racy bit operations on the current task's flags. Data-race filtering only applies to plain read accesses of word-size or smaller values. If exactly one bit changed, the race is ignored unless the values look like a boolean transition involving bit 0 and zero.

## Dependencies
- `CONFIG_KCSAN_PERMISSIVE`.
- Bit counting via `hweight64()`, task access through `current`, and KCSAN access-type conventions from the core runtime.

## Integration Points
- `core.c` calls `kcsan_ignore_address()` before reporting non-assert races.
- `core.c` calls `kcsan_ignore_data_race()` when deciding whether an observed value change should force a report.
- The file is intentionally separate from core code so relaxed policies are auditable.

## Risks
- Suppression rules can hide real bugs; comments explicitly state the ignored races are not generally safe.
- The one-bit heuristic assumes many such patterns are tolerated, which may not hold for all memory-ordering-sensitive state.
- Boolean-looking transitions are reported as an exception, but other subtle one-bit protocol bugs may still be suppressed.

## Test/Build Signals
- Active only with `CONFIG_KCSAN_PERMISSIVE=y`.
- `core.c` logs non-strict mode when permissive mode is configured.
- KCSAN KUnit includes one-bit value-change scenarios that exercise permissive-style expectations depending on config.

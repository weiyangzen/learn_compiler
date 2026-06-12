# Research: sources/linux/drivers/regulator/dbx500-prcmu.c

## Purpose

`dbx500-prcmu.c` provides common UX500 regulator support for PRCMU-backed drivers. It maintains a global active power-state reference count and, when regulator debug is enabled, exposes debugfs files for current regulator state and power-state count.

## Important APIs and Data Structures

- `power_state_active_cnt` and `power_state_active_lock` implement a spinlock-protected global counter.
- `power_state_active_enable()` increments the active-count.
- `power_state_active_disable()` decrements the count and warns/errors on unbalanced disable.
- `power_state_active_get()` is a debug-only locked read helper.
- `struct ux500_regulator_debug` stores the debugfs directory, regulator table, regulator count, and before/after suspend state arrays.
- `ux500_regulator_debug_init()` and `ux500_regulator_debug_exit()` create and destroy debugfs state when `CONFIG_REGULATOR_DEBUG` is enabled.

## Control Flow

Normal builds always provide the active-count increment/decrement helpers. Debug builds additionally create `/sys/kernel/debug/ux500-regulator/status` and `power-state-count`, store the registered regulator array, allocate before/after suspend state buffers, and expose seq-file show handlers. Exit removes the debugfs subtree and frees buffers.

## Dependencies

- Shared `struct dbx500_regulator_info` from `dbx500-prcmu.h`.
- Debugfs and seq-file APIs when `CONFIG_REGULATOR_DEBUG` is enabled.
- Regulator descriptors supplied by a caller such as `db8500-prcmu.c`.

## Integration Points

- `db8500-prcmu.c` calls the active-count helpers when non-excluded software rails are enabled or disabled.
- `db8500-prcmu.c` passes its static regulator table into `ux500_regulator_debug_init()`.
- Debugfs output reads `info->desc.name` and `info->is_enabled` directly from the shared regulator table.

## Risks

- The active-count API does not track callers individually; it only detects underflow at disable time.
- Debug state buffers are allocated but this file does not show suspend hooks populating them, so before/after fields may remain default unless other code updates them.
- Debugfs creation return values are not checked, which is common but means missing files may not fail init.
- The debug helper stores a raw pointer to the caller's regulator array; that array must outlive debugfs.

## Test and Build Signals

- Build both with and without `CONFIG_REGULATOR_DEBUG`; the header provides stubs for non-debug builds.
- Unit-style tests should exercise balanced and unbalanced active-count operations.
- Debug builds should verify debugfs files render regulator names and current enable state.
- Remove-path tests should call debug exit after init and check repeated probe/remove does not leak buffers.

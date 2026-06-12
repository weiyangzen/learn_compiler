# Research: sources/linux/drivers/dpll/zl3073x/ref.h

## Purpose
This header defines the cached representation of an input reference and publishes inline helpers for frequency, sync control, differential mode, enablement, and status interpretation.

## Important APIs/Data Structures
`struct zl3073x_ref` contains mutable config (`phase_comp`, `esync_n_div`, base/mult/ratio values, `sync_ctrl`), invariant `config`, and runtime status (`ffo`, `meas_freq`, `mon_status`). Public APIs are the fetch/get/set/update functions and `zl3073x_ref_freq_factorize()`. Important inline helpers include `zl3073x_ref_freq_get/set()`, `zl3073x_ref_sync_mode_get/set()`, `zl3073x_ref_sync_pair_get/set()`, `zl3073x_ref_is_diff()`, `zl3073x_ref_is_enabled()`, and `zl3073x_ref_is_status_ok()`.

## Control Flow
The header’s inline helpers are embedded widely in property generation, pin registration filtering, monitoring, and set operations.

## Dependencies
It depends on `regs.h`, math helpers, and kernel bitfield support. `struct zl3073x_dev` is forward-declared.

## Integration Points
`ref.c`, `core.h`, `prop.c`, and `dpll.c` all use these helpers to keep reference semantics centralized.

## Risks
The frequency helper combines base, multiplier, and FEC ratios; misunderstanding that formula would lead to wrong frequency reporting or unsupported programming attempts. Signed phase-comp handling is also sensitive to register width and later sign extension.

## Test/Build Signals
Compile-time use across the driver is broad. Runtime validation comes from correct input frequency reporting, correct diff/single-ended behavior, and correct monitor-state interpretation.

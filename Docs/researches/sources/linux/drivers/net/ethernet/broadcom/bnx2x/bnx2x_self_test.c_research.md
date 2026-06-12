# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_self_test.c

## Purpose

This file implements the bnx2x idle self-test engine for Broadcom NetXtreme II Ethernet hardware. It encodes a large register-check database, filters checks by chip generation, reads hardware registers through the driver register-access path, evaluates predicate functions, logs failures by severity, and returns the number of hard idle-check errors found.

## Important APIs/Data Structures

- `bnx2x_idle_chk(struct bnx2x *bp)` is the only non-static API in this file. It initializes chip-type state, scans the self-test database, dispatches each record by macro type, and returns `idle_chk_errors`.
- `struct st_record` is the database row format. Each row carries a chip mask, macro selector, primary and secondary registers, loop count, register stride, predicate callback, optional third register, severity, failure message, and predicate arguments.
- `struct st_pred_args` is the predicate input block. It stores register values in `val1` and `val2` and up to four immediate operands from the database row.
- `st_database[ST_DB_LINES]` is the core idle-check table. The table has 468 entries covering PCIe/PGLUE/PXP2, queue manager, CDU/CFC, NIG, and other hardware block idle or error conditions.
- Predicate helpers such as `peq`, `pneq`, `pand_neq`, `pand_neq_x2`, `pneq_err`, `pgt`, `pneq_r2`, `plt_sub_r2`, `pne_sub_r2`, `prsh_and_neq`, `peq_neq_r2`, and `peq_neq_neq_r2` provide the reusable comparison language used by the database rows.
- Severity constants distinguish hard errors, warnings, and no-traffic idle errors: `IDLE_CHK_ERROR`, `IDLE_CHK_WARNING`, and `IDLE_CHK_ERROR_NO_TRAFFIC`.

## Control Flow

- `bnx2x_idle_chk()` resets `idle_chk_errors` and `idle_chk_warnings`, derives global chip booleans from `CHIP_IS_E1`, `CHIP_IS_E1H`, `CHIP_IS_E2`, `CHIP_IS_E3A0`, and `CHIP_IS_E3B0`, then loops over all `ST_DB_LINES`.
- Each database row is copied to a local `struct st_record rec`. Rows whose `chip_mask` does not match the current chip generation are skipped before any register reads.
- Macro `1` reads one register, runs the predicate, and logs one message if the predicate reports failure.
- Macro `2` loops over a register range using `loop` and `incr`, reads one value per iteration, and logs the failing loop index.
- Macro `3` reads two explicit registers and passes both values to the predicate.
- Macro `4` is marked unused to date, but still contains range logic that reads from `reg1` and a shifted value from `reg2`.
- Macro `5` reads two registers, then conditionally evaluates the predicate only when a third condition register is nonzero.
- Macro `6` delegates to `bnx2x_idle_chk6()`, which decodes QM pointer-table entries and separately compares read/write pointers and read/write banks.
- Macro `7` delegates to `bnx2x_idle_chk7()`, which checks valid CFC/CID entries, extracts connection type differently for E1/E1H versus E2/E3 chips, reads an activity counter, and validates the connection-type/activity pairing.
- After the database scan, the function returns the hard error count. If the net device is running, it also emits a success or failure summary through the driver's logging macros.

## Dependencies

- The file includes Linux kernel headers for core types and `struct net_device` state, plus `bnx2x.h` for `struct bnx2x`, chip-generation macros, register constants, logging macros, and `REG_RD()`.
- Hardware access depends on `REG_RD(bp, addr)`. The database is meaningful only when the device register window is initialized and safe to read.
- Runtime status depends on `netif_running(bp->dev)` from the networking core.
- Logging depends on `BNX2X_ERR()` and `DP()` with message classes such as `NETIF_MSG_HW` and `BNX2X_MSG_IDLE`.
- Many database rows reference register constants defined outside this file through the bnx2x header stack; immediate numeric rows and symbolic register rows are mixed in the same table.

## Integration Points

- `bnx2x_idle_chk()` is the integration boundary: callers pass the adapter state and receive the count of hard idle-check errors.
- The function mutates file-static counters and chip booleans during each invocation. These globals are internal to this file, but they make the implementation effectively single-run stateful while a check is executing.
- Predicate `pneq_err()` integrates with the accumulated `idle_chk_errors` count, allowing some warning rows to become relevant only after earlier hard errors have been observed.
- The register database integrates with chip-specific hardware layout through `chip_mask`; the same engine can run against E1, E1H, E2, E3 A0, and E3 B0 devices while skipping inapplicable rows.
- Macro-specific paths encode hardware-block knowledge that cannot be represented as a simple one-register predicate, especially QM pointer/bank consistency and CFC/CID connection-state validation.

## Risks

- The database is large and positional. `ST_DB_LINES` must match the initializer count, and row fields must stay aligned with `struct st_record`; a shifted field can turn into unsafe register reads or misleading diagnostics.
- Register reads can be intrusive or invalid if run against the wrong chip state. The chip mask is the main guard against reading generation-specific addresses.
- File-static state means concurrent invocations would share `idle_chk_errors`, `idle_chk_warnings`, and chip flags. The expected usage should serialize calls or otherwise tolerate shared diagnostic state.
- `IDLE_CHK_ERROR_NO_TRAFFIC` logs informationally and does not increment `idle_chk_errors`; callers must not interpret a zero return as proof that every idle-related condition was clean.
- Macro `7` depends on different bit layouts for early and later chips. Any hardware definition drift in the CFC info RAM format would silently corrupt the extracted connection type.
- Failure messages are formatted into a fixed `MAX_FAIL_MSG` buffer. `snprintf()` bounds writes, but truncation could remove useful register context from logs.

## Test/Build Signals

- Compile-time signal: this file must compile with the bnx2x driver headers that provide `struct bnx2x`, `REG_RD`, chip predicates, register constants, and logging macros.
- Link-time signal: external callers can only use the exported C symbol `bnx2x_idle_chk`; all predicates and helper routines are private to this translation unit.
- Runtime signal: successful execution logs either a completion message with warning count or a failure message with error and warning counts when `netif_running(bp->dev)` is true.
- Diagnostic signal: individual failures include the database row's `fail_msg`, read register values, and sometimes loop indices, pointer values, bank values, or CFC activity values.
- Behavioral signal: a nonzero return indicates hard idle-check errors; warnings and no-traffic informational conditions may still have been logged even when the return value is zero.

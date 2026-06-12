# Research: sources/linux/drivers/md/dm-vdo/dump.c

## Purpose

`dump.c` implements diagnostic dump support for dm-vdo. It parses dump options, logs device-wide state, work queues, hash zones, data VIO pools, VDO status, memory usage, and compact per-data-VIO information for debugging hangs or shutdown issues.

## Important APIs and Data Structures

- `enum dump_options` and `enum dump_option_flags` define selectable dump categories: queues, VIO pool, VDO status, and a flag that replaces defaults.
- `DEFAULT_DUMP_FLAGS` enables queue and VDO status dumps by default.
- Public APIs are `vdo_dump()`, `vdo_dump_all()`, and `dump_data_vio()`.
- `parse_dump_options()` recognizes `viopool`, `vdo`, `pools`, `queues`, `threads`, `default`, and `all`.
- `dump_vio_waiters()` logs all data VIOs waiting on a `vdo_wait_queue`.
- `encode_vio_dump_flags()` creates compact one-character flags for errors, waiter membership, duplicate status, partial block, zero block, and discard state.

## Control Flow

`vdo_dump()` parses user-supplied arguments and then calls `do_dump()`. Unknown options log warnings and return `-EINVAL`. With no overriding option, default queue and VDO status dumps are included.

`do_dump()` logs the trigger reason, active and maximum data VIO pool requests, outstanding bios, and the device name. It conditionally dumps work queues, always dumps hash zones, dumps the data VIO pool with optional full pool details, conditionally dumps VDO status, reports memory usage, and logs an end marker.

`vdo_dump_all()` bypasses option parsing and calls `do_dump()` with all bits set.

`dump_data_vio()` is designed as a pool-buffer dump callback. It formats completion state, allocation/logical/duplicate block numbers, flush generation, operation name, compact flags, and logical waiters.

## Dependencies

This file depends on VDO logging, memory reporting, string utilities, constants, data VIO fields, dedupe diagnostics, funnel work queues, I/O submitter queue dumping, VDO state dumping, and wait-queue iteration. It uses Linux module infrastructure and basic string comparison.

## Integration Points

- `dm-vdo-target.c` calls `vdo_dump()` for `dmsetup message dump ...` and `vdo_dump_all()` on shutdown if requested.
- `dedupe.c` provides `vdo_dump_hash_zones()`.
- Data VIO pool code can use `dump_data_vio()` as a callback to dump active VIOs.
- Work queue implementation supplies `vdo_dump_work_queue()`, and global memory accounting supplies `vdo_report_memory_usage()`.

## Risks

- `is_arg_string()` uses prefix matching with `strncasecmp(arg, option, strlen(option))`, so longer strings with a valid option prefix are accepted.
- `dump_data_vio()` uses static buffers and assumes only one dump runs at a time. Concurrent dumps can garble output.
- Dumping may produce many log lines and can stress logging infrastructure; the code intentionally uses compact output.
- `do_dump()` calls `vdo_dump_hash_zones(vdo->hash_zones)` unconditionally, so callers must ensure hash zones exist when dumps are possible.
- Diagnostic reads are mostly best-effort and may observe moving state rather than a fully quiesced snapshot.

## Test/Build Signals

- Option parsing tests should cover defaults, `all`, aliases `queues`/`threads`, pool-only overrides, and invalid option returns.
- Dump smoke tests should verify no NULL dereference during normal running, suspend, and shutdown-triggered dumps.
- Formatting tests can validate flag encoding combinations and block-number output for duplicate, allocated, and unallocated VIOs.
- Build should confirm `dump_data_vio()` matches the expected `buffer_dump_function` signature used by pool dumping.

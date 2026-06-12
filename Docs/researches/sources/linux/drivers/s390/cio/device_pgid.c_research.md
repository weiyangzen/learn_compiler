# Research: sources/linux/drivers/s390/cio/device_pgid.c

## Purpose
`device_pgid.c` handles CCW path verification and path-group ID operations. It senses PGIDs, establishes or resigns path groups, falls back to NOOP verification when grouping is unsupported, disbands path groups, and implements the steal-lock operation for boxed/reserved devices.

## Important APIs and Data Structures
- Exposes `ccw_device_verify_start()`, `ccw_device_disband_start()`, and `ccw_device_stlck()`.
- Uses `struct pgid` arrays in `cdev->private->dma_area->pgid[8]`, path masks (`pgid_valid_mask`, `pgid_todo_mask`, `path_noirq_mask`, `path_notoper_mask`, `pgid_reset_mask`), and `struct ccw_request`.
- Builds CCWs for `CCW_CMD_NOOP`, `CCW_CMD_SENSE_PGID`, `CCW_CMD_SET_PGID`, `CCW_CMD_STLCK`, and `CCW_CMD_RELEASE`.
- Uses SPID function bits for establish, resign/disband, and multipath mode.

## Control Flow
- `ccw_device_verify_start()` initializes target path-group/multipath flags from device options and calls `verify_start()`.
- `verify_start()` clears path state, chooses SENSE PGID if path grouping is enabled, otherwise scans paths with NOOP.
- SENSE PGID callbacks collect per-path PGID data, classify mismatches/reservations/resets, and either finish, retry without grouping/multipath, wipe unknown path groups, or start SET PGID.
- SET PGID callbacks update verified path masks, handle timeout/no-access conditions, and restart with reduced feature flags on unsupported grouping.
- Disband and steal-lock are separate request flows that notify `ccw_device_disband_done()` or complete a synchronous `ccw_device_stlck()` wait.

## Dependencies
- Depends on generic request handling, `cio_commit_config()` for multipath configuration, device FSM completion callbacks, subchannel path masks, and global channel-subsystem PGID data.
- Uses CIO debug tracing for verification, SENSE PGID, NOOP, disband, wipeout, and steal-lock events.

## Integration Points
- The device FSM starts verification on online, path events, boxed recovery, and delayed verification.
- `device_ops.c` exposes options that influence path-group and multipath target state.
- CSS path evaluation and channel-path recovery depend on the verified path mask `sch->vpm`.

## Risks
- Per-path bitmask iteration is sensitive to `lpm_adjust()` order and right shifts; off-by-one path selection would target the wrong CHPID.
- Unknown PGID state after timeouts can force wipeout and retry, which is necessary but disruptive.
- Reserved-by-other-users PGIDs return `-EUSERS` and box the device; callers need to distinguish that from no-path.
- Steal-lock performs synchronous wait and state mutation under locks; interruption and cancellation handling must remain balanced.

## Test/Build Signals
- Build coverage must include PGID command constants, `struct pgid`, and request callbacks.
- Runtime signals are CIO messages beginning `vrfy`, `snid`, `wipe`, `disb`, and `stlck`, plus changes to `sch->vpm` and `sch->config.mp`.
- Test scenarios should include grouping supported, grouping unsupported fallback, multipath unsupported fallback, no IRQ on a path, path reserved elsewhere, PGID mismatch, disband on offline, and interrupted steal-lock.

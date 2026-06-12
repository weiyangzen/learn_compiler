# Research: sources/linux/drivers/scsi/scsi_debugfs.c

## Purpose

`scsi_debugfs.c` provides the SCSI mid-layer debugfs request formatter used by the block layer when `CONFIG_BLK_DEBUG_FS` is enabled. Its exported surface is small: it renders SCSI-specific state for a `struct request`, including command bytes, retry counters, timeout age, result code, and command flags.

The file is diagnostic infrastructure rather than I/O policy. It helps developers inspect in-flight or errored SCSI requests through block debugfs without changing command execution.

## Important APIs and Data Structures

- `scsi_show_rq(struct seq_file *m, struct request *rq)` is the public formatter declared in `scsi_debugfs.h` and wired into `scsi_lib.c` through the blk-mq `.show_rq` callback.
- `scsi_flags_show()` prints a pipe-separated set of command flags, using symbolic names where known and numeric bit numbers otherwise.
- `scsi_cmd_list_info()` checks whether a command is on `shost->eh_abort_list` or `shost->eh_cmd_q`.
- `scsi_cmd_flags[]` maps `SCMD_TAGGED`, `SCMD_INITIALIZED`, and `SCMD_LAST` bits to readable names.

The main data structures are `struct request`, its embedded SCSI PDU `struct scsi_cmnd`, `struct Scsi_Host`, and `struct seq_file`.

## Control Flow

`scsi_show_rq()` converts the block request to `struct scsi_cmnd` with `blk_mq_rq_to_pdu()`. It computes elapsed allocation time from `cmd->jiffies_at_alloc` and the request timeout from `rq->timeout`.

If `SCMD_INITIALIZED` is set, it formats the CDB through `__scsi_format_command()`, calls `scsi_cmd_list_info()` to determine whether the command is currently linked on an error-handling list, and prints command, retries, allowed retries, result, list membership, timeout, and allocation age.

It always prints the `.flags=` field and delegates flag decoding to `scsi_flags_show()`. `scsi_cmd_list_info()` takes `shost->host_lock` with the cleanup-based `guard(spinlock_irq)` helper before walking the two error-handling lists.

## Dependencies

This file depends on the block request PDU layout used by SCSI blk-mq, the SCSI command and host structures, `seq_file` formatting, jiffies conversion helpers, and SCSI CDB formatting from `scsi_dbg.h`.

Its local dependency is `scsi_debugfs.h`. It also indirectly depends on the error-handler list conventions maintained by `scsi_error.c` and request setup in `scsi_lib.c`.

## Integration Points

- `scsi_lib.c` registers `scsi_show_rq` as `blk_mq_ops.show_rq` when block debugfs support is available.
- `scsi_logging.c` provides `__scsi_format_command()`, used here to produce the human-readable CDB.
- Error recovery paths in `scsi_error.c` maintain `eh_abort_list` and `eh_cmd_q`, which this file exposes as diagnostic annotations.

## Risks

- The formatter walks error-handler lists under `host_lock`; any change to those lists' locking rules must keep this diagnostic path aligned.
- `scsi_flags_show()` iterates over `BITS_PER_LONG` using the address of the passed `flags` value, so it only reports bits representable in an unsigned long.
- Uninitialized commands intentionally skip CDB and retry details, so debug output can look sparse before `SCMD_INITIALIZED` is set.
- Adding new `SCMD_*` flags without updating `scsi_cmd_flags[]` is not fatal, but debugfs will print numeric bit indexes instead of names.

## Test/Build Signals

- Build coverage requires `CONFIG_BLK_DEBUG_FS` paths in `scsi_lib.c` to see the prototype and link `scsi_show_rq()`.
- Runtime validation is via block debugfs request dumps: initialized requests should show formatted CDB, retry state, result, timeout, age, and symbolic flags.
- Error-handler diagnostics can be checked by forcing timeout or recovery cases and verifying list annotations such as `on eh_abort_list` or `on eh_cmd_q`.

# Research: sources/linux/drivers/scsi/scsi_debugfs.h

## Purpose

`scsi_debugfs.h` is the private declaration point for SCSI debugfs request formatting. It keeps consumers from including the implementation file and avoids pulling full type definitions into every caller.

## Important APIs and Data Structures

- Forward declares `struct request`.
- Forward declares `struct seq_file`.
- Declares `void scsi_show_rq(struct seq_file *m, struct request *rq);`.

The header contains no concrete data structures, inline logic, or configuration logic.

## Control Flow

There is no executable control flow in this header. Its only effect is compile-time: files that need the debugfs request formatter can type-check calls to `scsi_show_rq()` without knowing the complete layouts of `struct request` or `struct seq_file`.

## Dependencies

The header intentionally depends only on opaque forward declarations. The implementation in `scsi_debugfs.c` supplies the real includes for block requests, seq files, SCSI commands, and SCSI hosts.

## Integration Points

- Included by `scsi_debugfs.c`, which defines `scsi_show_rq()`.
- Included by `scsi_lib.c`, which assigns `scsi_show_rq` to the blk-mq debugfs `.show_rq` operation under `CONFIG_BLK_DEBUG_FS`.

## Risks

- Prototype drift between this header and `scsi_debugfs.c` would break callers at build time.
- Adding richer debugfs helpers here would increase include coupling unless forward declarations remain sufficient.
- The header has no include guard; that is acceptable for the current single declaration pattern but would become riskier if definitions or macros were added.

## Test/Build Signals

- A successful SCSI mid-layer build with block debugfs enabled confirms the declaration matches the implementation and blk-mq callback type.
- Since the file has no runtime logic, meaningful testing occurs through `scsi_debugfs.c` output and `scsi_lib.c` registration.

# Research: sources/linux/drivers/scsi/qedi/qedi_gbl.h

## Purpose

`qedi_gbl.h` is the cross-file declaration hub for qedi. It exposes globals, transport objects, QED operation pointers, debugfs descriptors, and driver functions implemented across qedi source files.

## Important APIs/Data Structures

- `qedi_do_not_recover` is exported as a real extern under `CONFIG_DEBUG_FS`; otherwise it compiles to constant `0`.
- `qedi_io_tracing` controls I/O trace logging.
- Extern objects include `qedi_host_template`, `qedi_iscsi_transport`, `qedi_ops`, `qedi_debugfs_ops`, `qedi_dbg_fops`, and `qedi_shost_groups`.
- Queue and task APIs include `qedi_alloc_sq()`, `qedi_free_sq()`, `qedi_get_task_idx()`, `qedi_clear_task_idx()`, `qedi_update_itt_map()`, and `qedi_get_task_tid()`.
- iSCSI send APIs include login, logout, TMF, text, NOP-Out, SCSI I/O, and cleanup functions.
- Recovery and event APIs include TCP/iSCSI error processing, connection recovery, device missing/available marking, MTU reset, and all-connection recovery.

## Control Flow

The header has compile-time control flow for debugfs availability. Runtime flow is defined by callers: qedi main and iSCSI transport paths call these declared functions to allocate queues, submit commands, process CQEs, and recover failed connections.

## Dependencies

The header includes `qedi_iscsi.h`, which supplies connection, endpoint, command, and work structures referenced by the prototypes. It also depends on types from SCSI, libiscsi, and QED headers transitively included through qedi headers.

## Integration Points

- `qedi_fw.c` implements many declared send, CQE, cleanup, and trace functions.
- `qedi_main.c` implements queue, task-ID, event, link, and recovery helpers referenced here.
- `qedi_iscsi.c` implements transport/session/connection pieces such as `qedi_iscsi_transport` and connection recovery helpers.
- `qedi_debugfs.c` provides debugfs externs when built.

## Risks

- This is a broad global namespace; signature changes ripple across several qedi objects.
- The non-debugfs `qedi_do_not_recover` macro makes debug behavior compile away, which is correct but can hide recovery-test paths in non-debugfs builds.
- Many prototypes operate on shared connection state, so callers must honor locking conventions defined in implementation files.

## Test/Build Signals

- Full qedi link success is the main signal because this header ties together symbols from multiple objects.
- Debugfs-on and debugfs-off builds both matter because `qedi_do_not_recover` changes from extern variable to constant macro.

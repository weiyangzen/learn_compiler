# Research: sources/linux/fs/xfs/xfs_log.h

## Purpose
`xfs_log.h` is the public XFS log manager interface used by transaction, mount, recovery, and metadata code. It defines log region type identifiers, helper functions for formatting and comparing log records, force flags, and exported log lifecycle/reservation/CIL functions.

## Important APIs/data structures
- `XLOG_REG_TYPE_*` constants classify each logged region, including buffer, inode, quota, transaction header, unmount, commit, intent/done formats, and attribute-name/value regions. `XLOG_REG_TYPE_MAX` records the current upper bound.
- `XFS_LOG_VEC_ORDERED` marks an ordered log vector that tracks ordering/pinning but does not write payload data.
- `xlog_calc_iovec_len` rounds payload lengths up to 32-bit alignment for log iovec sizing.
- `xlog_format_start`, `xlog_format_commit`, and `xlog_format_copy` are the formatting helpers used by item `iop_format` implementations to append typed regions into `struct xlog_format_buf`.
- `_lsn_cmp` and `XFS_LSN_CMP` compare LSNs by cycle and block without treating the value as an endian-sensitive flat integer.
- Public log control APIs include `xfs_log_force`, `xfs_log_force_seq`, `xfs_log_mount`, `xfs_log_mount_finish`, `xfs_log_mount_cancel`, `xfs_log_unmount`, `xfs_log_quiesce`, `xfs_log_clean`, and `xfs_log_writable`.
- Reservation and ticket APIs include `xfs_log_reserve`, `xfs_log_regrant`, `xfs_log_ticket_get`, and `xfs_log_ticket_put`.
- CIL-facing declarations include `xlog_cil_process_committed`, `xfs_log_item_in_current_chkpt`, and checkpoint force helpers exposed through the implementation files.

## Control flow
This header does not implement the log state machine, but it defines the entry points used by higher layers. Mount code constructs and finishes the log through `xfs_log_mount` and `xfs_log_mount_finish`; transaction code reserves space with `xfs_log_reserve`, commits through CIL internals, and regrants or releases tickets; filesystem sync paths call `xfs_log_force` or `xfs_log_force_seq`; unmount/freeze paths call `xfs_log_quiesce`, `xfs_log_clean`, and `xfs_log_unmount`; read verifiers can call `xfs_log_check_lsn`.

The formatting flow starts when a log item wants to serialize data into a prepared log vector. It calls `xlog_format_start` to reserve a typed iovec slot, writes or copies payload data, and calls `xlog_format_commit` to publish the aligned length. `xlog_format_copy` packages the common start/copy/commit sequence.

## Dependencies
The header assumes XFS core types such as `xfs_lsn_t`, `xfs_csn_t`, `xfs_daddr_t`, `xlog_tid_t`, `struct xfs_mount`, `struct xfs_buftarg`, `struct xfs_log_item`, `struct xfs_item_ops`, `struct xfs_trans`, and `struct xlog` are declared by surrounding XFS headers. It depends on standard kernel helpers such as `roundup`, `memcpy`, and the `CYCLE_LSN`/`BLOCK_LSN`/`xlog_assign_lsn` LSN macros from log-format/shared headers.

## Integration points
This is the shared contract between `xfs_log.c`, `xfs_log_cil.c`, transaction code, item-format implementations, mount/unmount code, and recovery/verifier code. The region type constants must match recovery decoding and item formatter expectations, because recovery interprets the on-disk operation stream using these identifiers. The CIL and item formatting helpers declared here allow item-specific code to build log vectors without depending on the private iclog implementation.

## Risks
Region type constants are part of the on-disk log format; renumbering or reusing values would break recovery compatibility. `xlog_calc_iovec_len` and the format helper contract must stay aligned with the private log-vector layout in `xfs_log_cil.c`; mismatched alignment or length accounting can corrupt log records or leak reservation space. LSN comparison must remain component-wise because treating LSNs as raw 64-bit values can introduce endian and wrap-ordering bugs.

## Test/build signals
Build coverage comes from any `CONFIG_XFS_FS` compile because this header is included widely by XFS transaction and logging code. Stronger signals include log recovery tests that exercise every `XLOG_REG_TYPE_*` family, transaction commit tests using item formatters, force/unmount tests using the lifecycle APIs, and metadata verifier tests that depend on correct LSN comparison behavior.

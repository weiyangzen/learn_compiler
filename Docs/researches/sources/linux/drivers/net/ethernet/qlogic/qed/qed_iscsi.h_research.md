# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_iscsi.h

## Purpose
`qed_iscsi.h` declares the internal QED iSCSI support interface and per-hwfn iSCSI state. It gates real implementations behind `CONFIG_QED_ISCSI` and provides no-op or error stubs when iSCSI support is disabled.

## Important APIs and Data Structures
- `struct qed_iscsi_info` contains a spinlock protecting connection resources, a free connection list, `max_num_outstanding_tasks`, async event context, and async event callback.
- Enabled-build APIs are `qed_iscsi_alloc`, `qed_iscsi_setup`, `qed_iscsi_free`, and `qed_get_protocol_stats_iscsi`.
- Disabled-build stubs return `-EINVAL` for allocation and make setup, free, and stats collection no-ops.

## Control Flow
When iSCSI is enabled, the core allocates `qed_iscsi_info`, initializes its lock during setup, and frees cached connection objects during teardown. Statistics callers can request iSCSI protocol stats with an `is_atomic` hint so the implementation chooses the correct PTT acquire path. When iSCSI is disabled, callers can compile but feature allocation fails cleanly.

## Dependencies
The header includes Linux list, slab, spinlock, QED chain, TCP common, public QED iSCSI interface, MCP, HSI, SPQ, and core QED headers. The callback type `iscsi_event_cb_t` and stats structs come from public QED iSCSI and MCP headers.

## Integration Points
QED core uses these declarations during feature allocation and teardown. MCP/protocol stats paths call `qed_get_protocol_stats_iscsi`. The implementation in `qed_iscsi.c` stores async callback state in `struct qed_iscsi_info` and protects the connection free list with its lock.

## Risks
The header does not expose connection internals, so all ownership rules live in `qed_iscsi.c`. Callers must handle `-EINVAL` from `qed_iscsi_alloc` when the feature is disabled. The lock only protects connection resource lists and CID allocation paths; upper layers must still obey lifecycle ordering around start, connection release, and stop.

## Test and Build Signals
Build coverage should include both enabled and disabled `CONFIG_QED_ISCSI` configurations. Runtime signals for enabled builds include successful allocation/setup/free and populated MCP iSCSI stats. Disabled builds should compile and reject iSCSI allocation without unresolved symbols.

# Research: sources/linux/include/linux/qed/qed_fcoe_if.h

## Purpose
`qed_fcoe_if.h` is the public FCoE client interface for QED. It exposes FCoE device info, offload parameters, task block allocation metadata, callbacks, statistics, and the `qed_fcoe_ops` operation table.

## Important APIs/Data Structures
- Stats and device info: `struct qed_fcoe_stats` and `struct qed_dev_fcoe_info`.
- Connection offload input: `struct qed_fcoe_params_offload`, including SQ PBL addresses, source/destination MACs, FC payload sizes, timers, VLAN, source/destination FC IDs, flags, and default queue index.
- Task storage: `struct qed_fcoe_tid` with up to `MAX_TID_BLOCKS_FCOE` task blocks.
- Callbacks: `struct qed_fcoe_cb_ops`, extending common callbacks with `get_login_failures`.
- Operations: `struct qed_fcoe_ops` with common ops, LL2 ops, device info, register, start/stop, acquire/release, offload/destroy, and stats functions.

## Control Flow
The normal sequence is get ops, use common startup, register callbacks, call `start()` to initialize firmware and receive task block metadata, acquire a connection handle/doorbell, offload the connection with FC and queue parameters, run FCoE I/O through firmware-defined queues, destroy/release the connection, read stats as needed, then stop the function.

## Dependencies
It includes `<linux/types.h>` and `qed_if.h`. It references `struct fc_addr_nw`, which is defined in `fcoe_common.h` and must be visible to code using the offload parameters.

## Integration Points
- `qed_fcoe_ops.ll2` links FCoE to the LL2 interface for link-layer control/discovery traffic.
- PF resource parameters for FCoE live in `qed_if.h`.
- Firmware-facing connection/task details are described in `fcoe_common.h`.

## Risks
- The header assumes consumers have the proper FCoE common definitions available when using `fc_addr_nw`.
- Doorbell and connection handles are opaque and must not be mixed across acquired connections.
- Task block sizing returned by `start()` must match firmware task context expectations.
- Login failure callback data can affect upper-layer error handling; missing registration loses diagnostics.

## Test/Build Signals
- Compile clients that include both public and common FCoE headers.
- Runtime tests should cover start/stop, acquire/release, connection offload/destroy, stats retrieval, and login failure callback paths.
- FCoE discovery/control traffic should validate the LL2 dependency.

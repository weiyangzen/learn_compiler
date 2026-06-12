# Research: sources/linux/include/linux/qed/qed_iscsi_if.h

## Purpose
`qed_iscsi_if.h` is the public iSCSI client interface for QED. It exposes iSCSI stats, device info, TCP/iSCSI offload/update parameters, task block metadata, callbacks, async event callback type, and the `qed_iscsi_ops` function table.

## Important APIs/Data Structures
- Callback type: `iscsi_event_cb_t` for firmware async events.
- Stats/device info: `struct qed_iscsi_stats` and `struct qed_dev_iscsi_info`.
- Connection identifiers and offload state: `struct qed_iscsi_id_params` and `struct qed_iscsi_params_offload`, including MAC/IP/port, TCP sequence/window/timer state, VLAN, MSS, scaling, TTL/TOS, and keepalive/retransmit state.
- Connection update: `struct qed_iscsi_params_update` with flags for header digest, data digest, initial R2T, immediate data, and PDU/sequence sizes.
- Task storage and callbacks: `struct qed_iscsi_tid` and `struct qed_iscsi_cb_ops`.
- Operations: `struct qed_iscsi_ops` plus `qed_get_iscsi_ops()` and `qed_put_iscsi_ops()`.

## Control Flow
A client obtains ops, initializes common QED resources, registers callbacks, starts iSCSI with task blocks and async event context, acquires a connection handle/doorbell, offloads TCP/iSCSI state, optionally updates negotiated session parameters, performs I/O through firmware queues, handles async events, clears SQ or changes MAC if needed, destroys/releases the connection, reads stats, and stops the function.

## Dependencies
It includes `<linux/types.h>` and `qed_if.h`. It depends conceptually on iSCSI firmware formats in `iscsi_common.h` and on LL2 through `qed_iscsi_ops.ll2`.

## Integration Points
- PF resource configuration for iSCSI is in `qed_if.h`.
- Firmware ramrod, CQE, WQE, and task formats are in `iscsi_common.h`.
- LL2 provides lower-level packet handling support for storage traffic and out-of-order paths.

## Risks
- Offload parameters must describe an exact live TCP connection; inconsistent sequence/window/timer fields can break the connection after handoff.
- Digest and R2T/immediate-data update flags must follow negotiated iSCSI session state.
- Opaque handles and firmware CIDs must remain paired with the correct connection lifecycle.
- Async event callbacks must tolerate firmware event ordering around destroy or stop.

## Test/Build Signals
- Compile iSCSI clients with this header and common QED headers.
- Runtime tests should cover start/stop, async events, connection acquire/offload/update/destroy, clear SQ, MAC change, stats, digest negotiation, and error/abort paths.

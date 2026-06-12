# Research: sources/linux/drivers/scsi/iscsi_tcp.c

## Purpose
Implements the software iSCSI-over-TCP transport data path, connecting libiscsi/libiscsi_tcp session logic to Linux TCP sockets and the SCSI host template.

## Important APIs/Data Structures
Key structures are `struct iscsi_sw_tcp_conn`, `struct iscsi_tcp_conn`, `struct iscsi_conn`, `struct iscsi_sw_tcp_host`, `struct iscsi_transport`, and `struct scsi_host_template`. The transport provides session, connection, parameter, stats, PDU allocation/init/xmit, and task helper callbacks through `iscsi_sw_tcp_transport`.

## Control Flow
Session creation allocates a SCSI host, registers it, sets up a libiscsi session, and allocates R2T pool state. Connection creation initializes TCP-private state and receive work. Binding validates a userspace socket fd, attaches socket callbacks, configures socket memory/reuse behavior, and primes header receive state. Receive callbacks either process data in socket callback context or queue work, feeding SKBs to `iscsi_tcp_recv_skb`. Transmit prepares header and optional data segments, sends through `sock_sendmsg`, manages digests/padding through `iscsi_segment`, and reports connection failure on hard errors.

## Dependencies
Depends on Linux TCP/socket APIs, SCSI host/device APIs, scsi_transport_iscsi, libiscsi, libiscsi_tcp, tracepoints, scatterlists, block queue limits, module parameters, and CRC/digest helpers.

## Integration Points
Registers the `"tcp"` iSCSI transport at module init. Open-iSCSI userspace binds sockets through the transport class, while the SCSI midlayer uses the host template for queueing and error handling. Sysfs parameter getters expose peer/local addresses and host IP through socket queries.

## Risks
Socket callback installation/restoration must be serialized correctly to avoid callbacks after teardown. Digest changes require a bound socket. Receive context changes with `recv_from_iscsi_q`, affecting locking and `MSG_DONTWAIT`. Data digest enables stable writes on devices, and incorrect segment accounting can break PDU framing.

## Test/Build Signals
Build as the `iscsi_tcp` module with libiscsi_tcp. Test login/logout, data-in/data-out, header and data digest combinations, socket close/reset, queued versus inline receive, parameter get/set, SCSI error recovery, module unload, and queue-limit stable-write behavior.

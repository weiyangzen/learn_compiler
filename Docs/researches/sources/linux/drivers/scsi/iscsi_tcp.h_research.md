# Research: sources/linux/drivers/scsi/iscsi_tcp.h

## Purpose
Defines private data structures for the software iSCSI/TCP transport implemented in `iscsi_tcp.c`.

## Important APIs/Data Structures
`struct iscsi_sw_tcp_send` tracks the outgoing header pointer plus current header and data segments. `struct iscsi_sw_tcp_conn` stores the bound socket, socket lock, receive work state, send state, saved socket callbacks, transmit/receive CRC accumulators, and custom counters. `struct iscsi_sw_tcp_host` links a SCSI host to its iSCSI session, and `struct iscsi_sw_tcp_hdrbuf` provides per-task header/AHS/digest storage.

## Control Flow
The header does not implement logic, but its fields drive connection lifecycle in the C file: bind sets `sock` and callbacks, receive paths use `recvwork` and `queue_recv`, transmit paths mutate `out.segment` and `out.data_segment`, and digest-enabled paths use the CRC fields.

## Dependencies
Depends on `<scsi/libiscsi.h>` and `<scsi/libiscsi_tcp.h>` for connection, task, and segment types, plus the kernel socket forward declaration.

## Integration Points
Included by the software TCP transport only. The structures are attached as driver-private data to libiscsi TCP connections and SCSI hosts, and the header buffer is allocated as per-task private storage by the transport.

## Risks
The socket pointer is externally visible through netlink/sysfs parameter paths and must be protected by `sock_lock`. Saved callback pointers must match exactly the socket currently bound. Header-buffer sizing must reserve room for optional AHS and header digest without overwriting task-private data.

## Test/Build Signals
Compile coverage comes from `iscsi_tcp.c`. Runtime signals include correct callback restoration on stop/destroy, digest CRC updates, custom stats values, and successful PDU allocation with maximum AHS plus digest.

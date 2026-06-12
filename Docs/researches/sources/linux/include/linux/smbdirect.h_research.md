# Research: sources/linux/include/linux/smbdirect.h

## Purpose
This header declares the kernel SMB Direct transport interface for SMB over RDMA. It exposes negotiated connection parameters, RDMA buffer descriptors, socket lifecycle calls, send/receive operations, RDMA read/write memory registration, and optional transport logging hooks.

## Important APIs/Data Structures
Key structures are `struct smbdirect_buffer_descriptor_v1`, `struct smbdirect_socket_parameters`, opaque `struct smbdirect_socket`, `struct smbdirect_send_batch`, `struct smbdirect_mr_io`, and `struct smbdirect_send_batch_storage`. Important APIs include socket creation for active and accepted connections, parameter setup/get, kernel settings setup, bind/listen/accept/connect/connect_sync/shutdown/release, connected-state waiting, send batching and iterator sends, receive into `msghdr`, RDMA read/write transmit, memory registration/deregistration, buffer descriptor fill, FRWR support probing, RDMA-capable netdev probing, and legacy debug proc output.

## Control Flow
An active user creates an SMB Direct socket, sets initial negotiated parameters and kernel RDMA settings, optionally binds, connects, waits for connection, sends iterators or RDMA read/write requests, receives messages, then shuts down and releases. A passive user creates an accepting socket from an RDMA CM ID or listens on a socket and accepts child sockets. RDMA I/O registers an iterator-backed memory region, fills protocol buffer descriptors from that registration, transmits read/write operations, and deregisters when done.

## Dependencies
It depends on Linux integer types, network devices, sockets/address types, `struct net`, RDMA CM and InfiniBand attributes, RDMA read/write helpers from `<rdma/rw.h>`, `iov_iter`, `msghdr`, `seq_file`, GFP flags, and IB polling context definitions. Protocol structures use little-endian packed fields matching SMB Direct wire expectations.

## Integration Points
SMB client/server RDMA transport code can use this as a lower-level socket abstraction while upper SMB layers consume the negotiated limits such as send/receive sizes, credits, read/write size, FRMR depth, and keepalive timeouts. Logging hooks let upper layers route transport diagnostics into their own debug facility.

## Risks
Packed wire structures require exact layout and endian handling. Parameter limits such as initiator depth, responder resources, credits, and maximum I/O sizes must match negotiated peer and RDMA device capabilities. Memory registration lifetimes must outlive descriptors and outstanding RDMA operations, and send batching must be flushed with correct `is_last` semantics.

## Test/Build Signals
Build with RDMA, SMB Direct users, and relevant InfiniBand providers enabled. Runtime signals include successful RDMA capability detection, connect/listen/accept paths, negotiated parameter propagation, send/receive credit behavior, RDMA read/write completion, keepalive handling, and debug proc/log output without use-after-free in memory-region teardown.

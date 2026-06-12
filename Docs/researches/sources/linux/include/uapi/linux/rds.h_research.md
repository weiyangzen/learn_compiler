# Research: sources/linux/include/uapi/linux/rds.h

## Purpose
Defines the Reliable Datagram Sockets userspace ABI for socket options, ancillary messages, statistics, RDMA operations, atomic operations, and zero-copy notifications.

## Important APIs/Data Structures
The header exports SOL_RDS option/cmsg constants, info/stat structures for IPv4 and IPv6 connections/messages/sockets/TCP/RDMA state, receive-path latency tracing structures, RDMA memory-region and vector structures, RDMA/atomic argument structures, notification structures, and zero-copy cookie limits.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `rds_info_counter`, `rds_info_connection`, `rds6_info_connection`, `rds_info_message`, `rds6_info_message`, `rds_info_socket`, `rds6_info_socket`, `rds_info_tcp_socket`, `rds6_info_tcp_socket`, `rds_info_rdma_connection`, `rds6_info_rdma_connection`, `rds_rx_trace_so`. Representative enums: `rds_message_rxpath_latency`. Representative macros: `_LINUX_RDS_H`, `RDS_IB_ABI_VERSION`, `SOL_RDS`, `RDS_CANCEL_SENT_TO`, `RDS_GET_MR`, `RDS_FREE_MR`, `RDS_RECVERR`, `RDS_CONG_MONITOR`, `RDS_GET_MR_FOR_DEST`, `SO_RDS_TRANSPORT`, `SO_RDS_MSG_RXPATH_LATENCY`, `RDS_TRANS_IB`, `RDS_TRANS_GAP`, `RDS_TRANS_TCP`, `RDS_TRANS_COUNT`, `RDS_TRANS_NONE`.

## Control Flow
Applications use RDS sockets with control messages to request RDMA, atomics, congestion, tracing, and zero-copy behavior; kernel fills info structures for diagnostics and returns notifications for RDMA completion or zero-copy transmit state.

## Dependencies
Includes `linux/types.h`, `linux/socket.h`, and `linux/in6.h` for fixed-width types, socket storage, and IPv6 addresses. Direct includes: `linux/types.h`, `linux/socket.h`, `linux/in6.h`. Include guard: `_LINUX_RDS_H`.

## Integration Points
Used by Oracle-style RDS applications, kernel RDS transports over TCP/RDMA, diagnostic tools, and high-performance database messaging paths.

## Risks
Complex control-message layouts and pointer/address fields create compat and validation risk. IPv4/IPv6 parallel structures must remain aligned in semantics, and zero-copy cookie limits are ABI-visible.

## Test/Build Signals
Signals include RDS module build coverage, socket option/cmsg tests, IPv4 and IPv6 info queries, RDMA/atomic validation tests, receive-trace decoding, and compat tests for pointer-bearing structs.

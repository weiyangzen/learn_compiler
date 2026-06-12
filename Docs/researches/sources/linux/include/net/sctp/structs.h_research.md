# Research: sources/linux/include/net/sctp/structs.h

## Purpose
This is the principal internal SCTP data-structure header. It defines socket, endpoint, association, transport, chunk, packet, input/output queues, bind address, stream, cookie, address-family, protocol-family, and statistics structures plus their manipulation prototypes.

## Important APIs/data structures
- Address and global state: `union sctp_addr`, `struct sctp_globals`, bind buckets/hash buckets, and global macros for SCTP hash tables and stream defaults.
- Socket/endpoint state: `struct sctp_sock`, optional `struct sctp6_sock`, `struct sctp_ep_common`, and `struct sctp_endpoint`.
- Protocol objects: `struct sctp_cookie`, `struct sctp_signed_cookie`, `union sctp_params`, `struct sctp_datamsg`, `struct sctp_chunk`, `struct sctp_packet`, and `struct sctp_transport`.
- Queues and addresses: `struct sctp_inq`, `struct sctp_outq`, `struct sctp_bind_addr`, `struct sctp_sockaddr_entry`, and skb control blocks.
- Stream state: `struct sctp_stream`, `sctp_stream_out`, `sctp_stream_in`, scheduler-specific extension fields, and stream accessors.
- Association state: `struct sctp_association` holds peer transport lists, TSN maps, timers, RTO/PMTU/congestion/window data, queues, stream state, AUTH/ADDIP/RECONF state, stats, and security ids.

## Control flow
The declarations encode the SCTP lifecycle: sockets own endpoints; endpoints own associations; associations own peer transports, streams, outqueues, ULP queues, timers, AUTH keys, and negotiated peer capabilities. Incoming packets become chunks in `sctp_inq`, state-machine processing produces chunks/events, outgoing data becomes `sctp_datamsg` fragments in `sctp_outq`, schedulers select stream chunks, and `sctp_packet` bundles chunks for transport transmit.

## Dependencies
The file depends on crypto SHA key structures, generic radix trees, rhashtable types, socket/IP/IPv6/SCTP headers, skbuffs, workqueues, SCTP AUTH, and SCTP subordinate headers for TSN maps, ULP events, ULP queues, and stream interleaving.

## Integration points
Nearly every other SCTP header in this work item references these structures. It links SCTP to inet sockets, net namespaces, route/dst cache, timers, workqueues, RCU, socket options, AUTH, ADDIP, PR-SCTP, RE-CONFIG, ndata interleaving, and SNMP/private association stats.

## Risks
This header concentrates lifetime-sensitive objects with refcounts, RCU heads, timers, lists, and skb control-block overlays. Association and transport fields encode protocol invariants for congestion control, PMTU, SACK/TSN tracking, and one-ASCONF-in-flight behavior. Stream accessors rely on generic radix entries existing for a SID. Changes to layout can affect usercopy whitelist assumptions and skb `cb` size constraints inherited through included headers.

## Test/build signals
Build signals are broad SCTP compilation across IPv4/IPv6, AUTH, PR-SCTP, ADDIP, RECONF, and stream schedulers. Runtime signals include bind/connect/listen, multihoming transport lookup, chunk allocation/free, retransmission, SACK/TSN map updates, stream scheduling, AUTH key flows, ASCONF, stream reset/add streams, PMTU and congestion behavior, and association teardown.

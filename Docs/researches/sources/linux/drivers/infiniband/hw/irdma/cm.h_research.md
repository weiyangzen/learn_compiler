# Research: sources/linux/drivers/infiniband/hw/irdma/cm.h

## Purpose
`cm.h` defines the IRDMA connection-manager contract used by `cm.c` and the rest of the driver. It captures MPA wire formats, TCP option constants, CM states/events, timer types, listener/node/core structures, connection info, and public CM API prototypes.

## Important APIs/Data Structures
Constants define MPA keys, MPA frame sizes, private-data limits, MPA v2/RTR flags, TCP flag masks, retry/timeouts, default TCP/CM parameters, and hash-table sizing. Enums define MPA flags, timer type, TCP option numbers, CM node states, MPA frame versions/keys, RDMA0 behavior, packet type, listener state, and CM event type.

Wire-format structures include `struct ietf_mpa_v1`, `struct ietf_mpa_v2`, and `struct ietf_rtr_msg`. TCP options use `struct option_base`, `struct option_mss`, `struct option_windowscale`, and `union all_known_options`. Runtime structures include `struct irdma_timer_entry`, `struct irdma_cm_tcp_context`, `struct irdma_apbvt_entry`, `struct irdma_cm_listener`, `struct irdma_mpa_priv_info`, `struct irdma_cm_node`, `struct irdma_cm_info`, `struct irdma_cm_event`, and `struct irdma_cm_core`.

Public APIs include `irdma_accept()`, `irdma_reject()`, `irdma_connect()`, listen create/destroy, ARP/table helpers, CM start/stop prototypes, loopback checks, interface notification, port-in-use checks, ACK send, loopback NOP, node ref removal, and established-qhash insertion.

## Control Flow
The header encodes the legal state-machine vocabulary rather than implementing it. `struct irdma_cm_node::state` moves through initialized, TCP handshake, MPA negotiation, offloaded, closing, and closed states. `struct irdma_cm_core` owns listener and connection hash tables, a TCP timer, an ordered event workqueue, stats, and function pointers for generation-specific CM frame/AH handling.

## Dependencies
The declarations assume IRDMA driver types such as `struct irdma_device`, `struct irdma_qp`, `struct irdma_pci_f`, `struct irdma_sc_dev`, `struct irdma_sc_qp`, and `struct irdma_puda_buf`, plus RDMA iw_cm and kernel list/hash/timer/refcount/workqueue primitives included by surrounding driver headers.

## Integration Points
`cm.c` implements most prototypes and fills all structures. Other driver files call these APIs from verbs, device setup/teardown, PUDA receive, interface notification, and QP disconnect paths. The function pointers in `irdma_cm_core` let generation-specific setup choose between AH-backed and UDA-backed frame creation/freeing.

## Risks
The header defines fixed wire-format sizes and private-data limits, so mismatches with MPA/TCP expectations can break interoperability. Many fields in `irdma_cm_node` are mutable across interrupt, timer, workqueue, and verbs contexts; users must follow the locking/refcounting discipline from `cm.c`. `IRDMA_MAX_CM_BUF` constrains private data plus MPA headers and must be checked before copies.

## Test/Build Signals
Build signals include all prototype users matching signatures and all CM structures visible to `cm.c`. Runtime validation should exercise every declared public API through connect/listen/accept/reject/disconnect paths, including IPv4, IPv6, VLAN, retransmit, reset, and interface-notify cases.

# Research: sources/linux/drivers/infiniband/hw/irdma/uda.h

## Purpose
`uda.h` declares Unreliable Datagram Addressing support for the IRDMA hardware layer. It defines address-handle metadata, address-handle objects, multicast-group operation entry points, and inline wrappers that translate create/modify/destroy requests into CQP opcodes.

## Important APIs and Data Structures
`struct irdma_ah_info` is the key data structure. It stores VSI, PD index, ARP index, source/destination IP addresses, flow label, AH index, VLAN tag/insertion flag, traffic class/TOS, hop limit, destination MAC, and validity flags for AH, IPv4, and loopback. `struct irdma_sc_ah` pairs a software device pointer with the AH information.

The API surface includes `irdma_sc_access_ah`, `irdma_access_mcast_grp`, `irdma_sc_add_mcast_grp`, and `irdma_sc_del_mcast_grp`. Inline helpers `irdma_sc_create_ah`, `irdma_sc_destroy_ah`, `irdma_sc_create_mcast_grp`, `irdma_sc_modify_mcast_grp`, and `irdma_sc_destroy_mcast_grp` bind common operations to the corresponding CQP opcodes.

## Control Flow
AH callers initialize an `irdma_sc_ah` with `irdma_sc_init_ah`, populate `irdma_ah_info`, then create or destroy the hardware object through the inline wrappers. Multicast callers update an in-memory multicast context with add/delete helpers and submit the resulting context to hardware through create, modify, or destroy wrappers.

## Dependencies
The header depends on `struct irdma_sc_dev`, `struct irdma_sc_vsi`, `struct irdma_sc_cqp`, `struct irdma_mcast_grp_info`, and `struct irdma_mcast_grp_ctx_entry_info` from adjacent driver headers. It also requires CQP opcode constants such as `IRDMA_CQP_OP_CREATE_ADDR_HANDLE` and Ethernet address sizing.

## Integration Points
`uda.c` implements the declared operations and consumes bit definitions from `uda_d.h`. PUDA IEQ logic uses AH creation/freeing to loop exception traffic back through a Gen2+ address handle. Higher-level RoCE/UD/multicast code can use the inline wrappers as the common CQP submission interface.

## Risks
`struct irdma_ah_info` mixes host-visible routing state and hardware indices; stale ARP/AH indices or incorrect IPv4/VLAN flags can produce bad packet steering. The inline wrappers provide no validation beyond what the implementation performs, so callers must provide coherent address family, MAC, PD, and VLAN data.

## Test/Build Signals
Build coverage requires opcode constants and multicast structs to be visible wherever `uda.h` is included. Runtime validation includes AH create/destroy completions, loopback AH use by IEQ, multicast context add/delete reference counts, IPv4 and IPv6 address encoding, and VLAN insertion behavior.

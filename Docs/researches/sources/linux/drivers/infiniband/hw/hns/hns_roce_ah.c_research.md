# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_ah.c

## Purpose
This file implements address handle creation and query for the HNS RoCE driver. It translates RDMA core `rdma_ah_attr` input into the driver's hardware address vector (`struct hns_roce_av`) and reports selected address-handle attributes back to userspace.

## Important APIs/Data Structures
- `get_ah_udp_sport()` derives a RoCE UDP source port from a GRH flow label, using a random valid encapsulation port when no flow label is set.
- `hns_roce_create_ah()` fills `struct hns_roce_ah.av` with port, GID index, rate, hop limit, flow label, UDP source port, traffic class, service level, DGID, DMAC, and HIP08 VLAN fields.
- `hns_roce_query_ah()` reconstructs `rdma_ah_attr` from the stored address vector.
- `struct hns_roce_ib_create_ah_resp` is used to return priority, traffic-class mode, and DMAC to userspace when `udata` is present.

## Control Flow
Creation starts by rejecting HIP08 userspace AH creation, then reads GRH data and local port metadata from RDMA core accessors. For RoCEv2 UDP encapsulation, it asks the hardware callback `get_dscp()` to map DSCP/traffic class to priority when supported. The selected SL is validated with `check_sl_valid()`, destination GID/MAC are copied, HIP08 VLAN state is loaded through `rdma_read_gid_l2_fields()`, and optional response data is copied to `udata`.

## Dependencies
The file depends on RDMA AH/GID helpers from `rdma/ib_addr.h` and `rdma/ib_cache.h`, the central HNS device definitions, and hardware v2 constants. Runtime behavior depends on `hr_dev->hw->get_dscp`, PCI revision IDs, `check_sl_valid()`, and RDMA core `ib_copy_to_udata()`.

## Integration Points
`hns_roce_create_ah()` and `hns_roce_query_ah()` are exported through the HNS `ib_device_ops` declared elsewhere. They integrate RDMA core AH semantics with HNS packet steering, VLAN handling, and DSCP-to-priority policy.

## Risks
The HIP08 userspace restriction is revision-sensitive and must remain aligned with ABI support. DSCP mapping failures propagate unless the callback returns `-EOPNOTSUPP`, so hardware callback behavior directly affects AH creation. Incorrect SL validation or VLAN extraction can lead to unreachable destinations or wrong traffic priority.

## Test/Build Signals
Build signals include type compatibility with RDMA AH APIs and `hns-abi` response structures. Runtime tests should cover kernel and userspace AH creation, RoCEv2 traffic class mapping, invalid SL rejection, HIP08 VLAN behavior, and AH query round-tripping.

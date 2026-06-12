# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_ah.c

## Purpose
This file implements OCRDMA address handle creation, destruction, query, and limited MAD processing. It builds hardware address-vector entries containing Ethernet, VLAN, IPv4/IPv6/IBoE GRH information for RoCE traffic.

## Important APIs and Data Structures
Public functions are `ocrdma_create_ah()`, `ocrdma_destroy_ah()`, `ocrdma_query_ah()`, and `ocrdma_process_mad()`. Helpers include `ocrdma_hdr_type_to_proto_num()` and `set_av_attr()`. The implementation writes `struct ocrdma_eth_vlan`, `struct ocrdma_eth_basic`, `struct ocrdma_grh`, `struct iphdr`, and `struct ocrdma_av` fields.

## Control Flow
Create validates that the AH is RoCE with GRH, refreshes service level if requested, reads VLAN data from the SGID attribute, allocates an AV, determines network header type, and calls `set_av_attr()`. That helper chooses the L3 protocol, configures optional VLAN/PFC tagging, fills source and destination MACs, records SGID index, writes Ethernet plus IPv4 or GRH-style header data, and marks VLAN validity. For user PDs with an AH table mapping, create writes an AH id plus optional L3/VLAN bits into userspace-visible memory. Destroy frees the AV. Query reconstructs AH attributes from the stored AV. MAD processing replies to performance management MADs with OCRDMA counters.

## Dependencies
The file depends on networking neighbor/netevent headers, RDMA address/MAD/cache helpers, `ocrdma.h`, `ocrdma_verbs.h`, `ocrdma_ah.h`, `ocrdma_hw.h`, and `ocrdma_stats.h`.

## Integration Points
Provider AH verbs call these functions from OCRDMA verbs code. Hardware allocation/free of AV entries is delegated to `ocrdma_alloc_av()` and `ocrdma_free_av()`. Performance MAD handling integrates with OCRDMA stats through `ocrdma_pma_counters()`.

## Risks
Header construction must match firmware expectations for VLAN, UDP encapsulation, IPv4, IPv6, and IBoE. `ocrdma_query_ah()` infers header offsets from AV validity and can misread if valid/VLAN bits are inconsistent. Userspace AH table indexing by DLID must remain within the mapped table assumptions made by ucontext setup.

## Test and Build Signals
Runtime tests should create AHs for VLAN and non-VLAN RoCE, IPv4/IPv6/IBoE GIDs, multicast/link-local/unicast destinations, query them, destroy them, and run perf MAD reads. Build signal is successful compilation of `ocrdma_ah.o` into `ocrdma.o`.

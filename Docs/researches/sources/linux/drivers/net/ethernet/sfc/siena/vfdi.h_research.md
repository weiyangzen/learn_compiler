# Research: sources/linux/drivers/net/ethernet/sfc/siena/vfdi.h

## Purpose
`vfdi.h` defines the Virtual Function Driver Interface ABI between a Siena VF guest driver and the PF driver. It specifies mailbox event bit fields, request/response operations, status DMA layout, filter flags, queue-init request formats, and VF peer-address publication.

## Important APIs/data structures
- VFDI event fields: `VFDI_EV_SEQ`, `VFDI_EV_TYPE`, and `VFDI_EV_DATA`, with request word, status, and reset event types.
- `struct vfdi_endpoint` carries a MAC address plus VLAN TCI.
- `enum vfdi_op` defines request opcodes for EVQ/RXQ/TXQ init, all-queue finalization, filter insert/remove, status page set/clear, and response.
- `struct vfdi_req` is a page-based variable-length request/response union for queue buffer addresses, MAC filter parameters, and status-page addresses.
- `struct vfdi_status` is the PF-to-VF status block with generation counters, VI scale, queue limits, RSS count, local endpoint, peer endpoint array, and timer quantum.

## Control flow
The header documents the protocol flow: a VF sends a page-aligned request DMA address split across four user events with incrementing sequence numbers; the PF DMAs the request page, writes response fields to the same page, and may asynchronously DMA status plus send status events. Reset notification is sent as a reset event on the VF's first event queue.

## Dependencies
It uses Ethernet address length, endian types, and driver page/DMA assumptions. `siena_sriov.c` is the primary consumer and enforces page alignment, queue limits, and request validation.

## Integration points
VF guest drivers must match this ABI exactly. PF-side VFDI handling in `siena_sriov.c` reads `struct vfdi_req`, writes `struct vfdi_status`, and generates events using the bit definitions in this header.

## Risks
This is a DMA ABI, so field layout, endian interpretation, flexible array placement, and structure extension rules are compatibility-critical. Invalid or malicious VF requests can point to bad DMA pages or excessive peer pages; the PF must validate every count and address. Status generation counters are required so guests can detect torn DMA updates.

## Test/build signals
Build signal is layout compatibility with `siena_sriov.c` offsets and `offsetof()` usage. Runtime signals include VFDI request success/failure codes, guest status updates with matching generation counters, and guest reset recovery after PF reset notifications.

# Research: sources/linux/drivers/scsi/fnic/wq_enet_desc.h

## Purpose
This header defines the 16-byte Ethernet work-queue descriptor and helpers for packing transmit DMA/offload metadata.

## Important APIs/Data Structures
`struct wq_enet_desc` contains DMA address, length, MSS/loopback flags, header length/offload flags, and VLAN tag. `wq_enet_desc_enc()` packs address, length, MSS, header length, offload mode, EOP, CQ-entry request, FCoE encapsulation, VLAN insertion, VLAN tag, and loopback. `wq_enet_desc_dec()` unpacks those fields for inspection.

## Control Flow
Transmit/FCoE encapsulation code fills a descriptor with `wq_enet_desc_enc()` before posting it through `vnic_wq_post()`. Completion or debug code can decode with `wq_enet_desc_dec()`.

## Dependencies
It depends on Linux endian helpers and the vNIC WQ layer honoring descriptor size and ownership barriers.

## Integration Points
This descriptor is the protocol-specific payload for generic `vnic_wq` transmit rings in FNIC FCoE send paths.

## Risks
Length, MSS, header length, and offload mode are masked and can be truncated. Incorrect EOP or CQ-entry flags alter completion behavior and can leak buffers or suppress completions.

## Test/Build Signals
Build validation covers helper users. Runtime signals include successful FCoE frame transmission, expected VLAN/offload behavior, and matching CQ completions.

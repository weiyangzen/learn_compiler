# Research: sources/linux/drivers/scsi/snic/wq_enet_desc.h

## Purpose
This header defines the 16-byte Ethernet work-queue descriptor format used by the vNIC queue layer and helper routines to encode and decode descriptor fields. It provides the bit-level contract for DMA address, transfer length, MSS, loopback, header length, offload mode, end-of-packet, completion entry request, FCoE encapsulation, VLAN insertion, and VLAN tag.

## Important APIs/data structures
`struct wq_enet_desc` is the descriptor written to the work queue ring. Fields are stored as little-endian `__le64` and `__le16` values. The `WQ_ENET_*` masks, shifts, and constants define field widths and offload modes.

`wq_enet_desc_enc()` fills a descriptor from host-order arguments. `wq_enet_desc_dec()` reverses the process, returning host-order field values through pointer arguments.

## Control flow
Encoding masks each argument to the field width, shifts it into the correct register halfword, converts to little endian, and stores the descriptor. Decoding reads little-endian fields, converts to CPU order, masks and shifts each component, and returns all descriptor attributes to the caller.

## Dependencies
The header depends on Linux endian helpers such as `cpu_to_le64()`, `cpu_to_le16()`, `le64_to_cpu()`, and `le16_to_cpu()`, plus fixed-width types. It is consumed by work-queue posting code that writes descriptors into DMA-visible rings before calling `svnic_wq_post()`.

## Integration points
The descriptor integrates the generic `struct vnic_wq` ring with the hardware transmit/FCoE queue format. Callers prepare the descriptor returned by `svnic_wq_next_desc()`, then post it via the vNIC work queue API. Completion handling later associates the descriptor with `struct vnic_wq_buf` state.

## Risks
The helpers silently mask oversized length, MSS, header length, and offload fields, so callers must validate values before encoding if truncation would be unsafe. EOP and CQ-entry flags drive hardware completion behavior; wrong values can leak buffers or suppress completions. Endianness conversion is essential because descriptors are little-endian hardware records.

## Test/build signals
Build signals include successful use by queue descriptor preparation code on both little- and big-endian builds. Unit-style validation can encode then decode representative descriptors and verify field round trips within mask limits. Runtime signals include successful DMA submission, correct completion generation when `cq_entry` is set, and no descriptor-format errors from hardware.

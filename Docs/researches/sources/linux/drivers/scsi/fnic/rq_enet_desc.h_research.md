# Research: sources/linux/drivers/scsi/fnic/rq_enet_desc.h

## Purpose
This header defines the 16-byte Ethernet receive-queue descriptor used by Cisco vNIC/FNIC queue code and helpers to encode/decode it.

## Important APIs/Data Structures
`struct rq_enet_desc` contains a DMA address, packed length/type field, and reserved padding. `enum rq_enet_type_types` names SOP and non-SOP descriptor types. `rq_enet_desc_enc()` writes little-endian address and packed metadata. `rq_enet_desc_dec()` reverses the packing into host-order address, type, and length.

## Control Flow
Receive-buffer setup code fills descriptors with `rq_enet_desc_enc()` before posting them through the RQ ring. Diagnostic or completion-side code can decode the descriptor fields with `rq_enet_desc_dec()`.

## Dependencies
The file depends on Linux endian helpers such as `cpu_to_le64`, `cpu_to_le16`, `le64_to_cpu`, and `le16_to_cpu`, and on the queue layer preserving this descriptor size.

## Integration Points
It integrates with `vnic_rq.h`/`vnic_rq.c` receive queues. It is protocol-specific descriptor vocabulary layered under generic vNIC ring management.

## Risks
Lengths are masked to 14 bits and type to 2 bits, so callers must validate values before encoding if truncation would be harmful. Endian conversion is required for device ABI correctness.

## Test/Build Signals
Successful FNIC builds validate the inline helper signatures. Runtime validation is indirect: posted RQ buffers must be consumed by hardware without length/type mismatches or DMA faults.

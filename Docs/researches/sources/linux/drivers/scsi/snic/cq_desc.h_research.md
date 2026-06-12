# Research: sources/linux/drivers/scsi/snic/cq_desc.h

## Purpose
This header defines the generic Cisco vNIC completion queue descriptor format and its decoder. It abstracts common CQ metadata extraction for work-queue completions and other CQ descriptor variants.

## Important APIs/Data Structures
`enum cq_desc_types` enumerates descriptor sources such as Ethernet work queue, descriptor copy, exchange work queue, Ethernet receive queue, and FCP receive queue. `struct cq_desc` is a 16-byte hardware descriptor containing completed index, queue number, type-specific bytes, and a packed type/color byte. `cq_desc_dec()` extracts descriptor type, color, queue number, and completed index.

## Control Flow
Callers read the current descriptor, invoke `cq_desc_dec()`, compare the decoded color against the CQ consumer color, and process entries until no new color is present or the work budget is exhausted. The decoder reads `type_color`, derives the color bit, issues `rmb()`, then reads the remaining descriptor fields.

## Dependencies
The header depends on kernel endian helpers, memory barrier support, and the hardware contract that the color byte is written last. It is included by `cq_enet_desc.h` and `vnic_cq.h`.

## Integration Points
`svnic_cq_service()` in `vnic_cq.h` is the primary consumer. It uses this decoder for CQ entries that acknowledge work-queue descriptors. The same layout is reused by Ethernet-specific descriptors through casting.

## Risks
Correctness depends on the color-bit protocol and the read memory barrier. Removing or weakening the barrier can allow stale descriptor reads. Field masks restrict queue numbers to 10 bits and completed indexes to 12 bits, so callers must align hardware queue sizing with these limits.

## Test/Build Signals
There are no standalone tests. Build coverage comes from any `snic` compile. Runtime signals are stable CQ servicing without stale completions, queue number mismatches, or completed-index wrap errors.

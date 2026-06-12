# Research: sources/linux/drivers/scsi/fnic/vnic_dev.h

## Purpose
This header declares the vNIC device abstraction used by FNIC queue, command, and notification code.

## Important APIs/Data Structures
`enum vnic_dev_intr_mode` names INTx, MSI, and MSI-X modes. `struct vnic_dev_bar` wraps mapped BAR metadata. `struct vnic_dev_ring` records coherent descriptor memory, alignment, descriptor size/count, and available descriptor count. The header declares resource lookup, descriptor ring lifecycle, command submission, firmware/spec/stat APIs, MAC/filter/notify APIs, link-state accessors, reset/open/enable lifecycle commands, and registration functions.

## Control Flow
Callers register a `vnic_dev`, initialize its command path, allocate rings through `vnic_dev_alloc_desc_ring()`, use device-command wrappers during bring-up/runtime, and unregister to release cached DMA command buffers.

## Dependencies
It depends on `vnic_resource.h` and `vnic_devcmd.h`. It provides fallback `readq()`/`writeq()` implementations for architectures lacking native 64-bit MMIO helpers.

## Integration Points
`vnic_cq`, `vnic_rq`, `vnic_wq`, `vnic_wq_copy`, and `vnic_intr` all consume this abstraction for resources and ring memory. FNIC top-level code uses the public command wrappers for firmware coordination.

## Risks
Symbol alias macros rename common vNIC names to FNIC-specific symbols to avoid ENIC collisions; typos in these aliases affect linkage. Ring alignment and descriptor count semantics are hardware ABI and must stay consistent with `vnic_dev.c`.

## Test/Build Signals
Build coverage is broad because nearly every FNIC vNIC file includes this header. Runtime validation is through queue allocation, command success, notification reads, and clean device removal.

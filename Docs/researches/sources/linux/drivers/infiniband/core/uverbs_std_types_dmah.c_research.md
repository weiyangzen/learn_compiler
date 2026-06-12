# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_dmah.c

## Purpose

`uverbs_std_types_dmah.c` implements DMA handle objects for uverbs. A DMAH captures optional placement or hint data, such as CPU id, TPH memory type, and processing hint bits, that can be associated with memory registration.

## Important APIs and Data Structures

The main handler is `UVERBS_METHOD_DMAH_ALLOC`; destruction uses `UVERBS_METHOD_DMAH_FREE` and `uverbs_free_dmah()`. Important structures include `ib_dmah`, `ib_uobject`, RDMA restrack entries, and the enum specification array `uverbs_dmah_mem_type[]`.

The object is declared as `UVERBS_OBJECT_DMAH` using IDR allocation. Optional attributes are CPU id, TPH memory type enum, and PH byte. `valid_fields` records which optional hints were supplied.

## Control Flow

Allocation creates a zeroed driver-sized `ib_dmah`. If a CPU id is present, it copies the value and checks that the CPU is in the current task's allowed CPU mask. If a TPH memory type is present, it records the selected enum id. If PH is present, it copies the byte and rejects bits outside the low two bits. The handler initializes device, uobject, use count, and restrack state, calls provider `alloc_dmah()`, then stores the object, adds restrack, and finalizes creation. Destroy rejects nonzero use count, calls provider `dealloc_dmah()`, removes restrack, and frees the object.

## Dependencies

The file depends on `rdma_core.h`, `uverbs.h`, `rdma/uverbs_std_types.h`, and `restrack.h`. It uses CPU mask helpers, provider ops `alloc_dmah` and `dealloc_dmah`, and RDMA restrack APIs.

## Integration Points

DMAH objects are consumed by regular MR registration in `uverbs_std_types_mr.c` through the optional `UVERBS_ATTR_REG_MR_DMA_HANDLE`. The uAPI definition requires both allocate and deallocate provider callbacks before exposing the object.

## Risks

CPU affinity validation is security-sensitive because userspace should not request unavailable CPUs. PH validation must match PCIe bit constraints. Use-count handling must prevent destruction while MRs still reference the DMAH. Provider failures after restrack initialization must release restrack state correctly.

## Test and Build Signals

Tests should allocate with each optional field, reject disallowed CPU ids, reject invalid PH bits, create an MR using a DMAH and verify busy destroy, and remove the provider while DMAH objects exist. Build signals include enum attribute parsing and provider-op gating.

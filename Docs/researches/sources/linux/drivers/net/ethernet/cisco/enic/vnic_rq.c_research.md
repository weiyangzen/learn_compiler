# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_rq.c

## Purpose
This file implements generic vNIC receive queue allocation, initialization, enable/disable, cleanup, and software buffer-ring construction.

## Important APIs/Data Structures
- `vnic_rq_alloc()` and `vnic_rq_alloc_with_type()` bind RQ MMIO control resources and allocate descriptor/buffer rings.
- `vnic_rq_init()` programs ring base, size, CQ index, error interrupt controls, and initial fetch/posted indexes.
- `vnic_rq_enable()`, `vnic_rq_disable()`, `vnic_rq_clean()`, and `vnic_rq_free()` manage lifecycle.
- Internal buffer blocks create a circular list of `struct vnic_rq_buf` entries.

## Control Flow
Allocation disables the hardware queue, allocates a coherent descriptor ring, and builds circular buffer metadata. Disable writes enable=0 twice to avoid stale mini-cache descriptors and waits for `running` to clear. Cleanup calls the supplied buffer cleaner for all descriptors, restores descriptor availability, uses the current hardware fetch index as the new ring start, resets posted index and enable state, then clears descriptors.

## Dependencies
Depends on `vnic_dev` resource/ring helpers, `vnic_rq.h` control layout, PCI DMA, delay helpers, and ENIC logging.

## Integration Points
Used by ENIC resource setup and RX refill/cleanup paths. ENIC-specific receive code fills descriptors through `vnic_rq_post()` and services completions against the `to_clean` pointer.

## Risks
The double-disable sequence documents a hardware race; simplifying it can reintroduce stale descriptor use. Cleanup must handle surprise removal via `fetch_index == 0xFFFFFFFF`.

## Test/Build Signals
Build checks generic RQ symbols. Runtime RX refill, queue disable timeouts, and cleanup after reset/removal are the main signals.

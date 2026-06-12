# Research: sources/linux/drivers/net/ethernet/microchip/fdma/fdma_api.c

## Purpose

This file implements the shared Microchip Frame DMA descriptor helper API. It initializes descriptor control blocks and data blocks, links DCB rings, allocates/free backing memory, and reports required memory sizes.

## Important APIs/Data Structures

- `fdma_db_add()` initializes one DB status field and fills its dataptr through `fdma->ops.dataptr_cb`.
- `__fdma_dcb_add()` initializes every DB in a DCB, links the previous `last_dcb` to the new DCB via a nextptr callback, marks the new DCB next pointer invalid, and stores DCB info.
- `fdma_dcb_add()` uses callbacks already stored in `fdma->ops`.
- `fdma_dcbs_init()` resets indices and creates the configured number of DCBs.
- `fdma_alloc_coherent()` and `fdma_free_coherent()` manage DMA-coherent descriptor memory.
- `fdma_alloc_phys()` and `fdma_free_phys()` allocate zeroed virtual memory and store a physical address with `virt_to_phys()`.
- `fdma_get_size()` and `fdma_get_size_contiguous()` calculate page-aligned allocation sizes.

## Control Flow

Initialization begins with caller-populated `struct fdma` fields such as `n_dcbs`, `n_dbs`, `db_size`, `size`, and callbacks. Allocation reserves memory. `fdma_dcbs_init()` sets `last_dcb` to the start of the DCB array, resets runtime indexes, then calls `fdma_dcb_add()` for each DCB. Each DCB addition initializes all DBs, links the previous DCB's `nextptr` to the newly added DCB, advances `last_dcb`, invalidates the new DCB's `nextptr`, and records `info`.

## Dependencies

The implementation depends on `fdma_api.h`, Linux DMA allocation APIs, `kzalloc()/kfree()`, page alignment, `virt_to_phys()`, and exported GPL symbols.

## Integration Points

- Exported helpers are intended for multiple Microchip switchcore drivers.
- Callback hooks let each user decide how DCB next pointers and DB data pointers are represented: DMA, physical, mapped, or contiguous layouts.
- The contiguous size and dataptr helpers in the header are meant to pair with `fdma_get_size_contiguous()`.

## Risks

- The code assumes `fdma->last_dcb`, `fdma->dcbs`, `n_dcbs`, and `n_dbs` are valid and consistent; there is no local bounds checking.
- `__fdma_dcb_add()` writes through `fdma->last_dcb->nextptr`, so callers must initialize `last_dcb` appropriately before adding descriptors.
- `fdma_alloc_phys()` uses `virt_to_phys()` on `kzalloc()` memory, which is only valid for users that truly need and can consume physical addresses.
- Callback failures can leave partially initialized DCB/DB state, so callers need cleanup or retry discipline.

## Test/Build Signals

Build signals include exported GPL symbols resolving for FDMA users. Unit or integration tests should validate ring linking, DB status and dataptr setup, callback failure propagation, allocation/free pairing, and size calculations for both descriptor-only and contiguous data layouts.

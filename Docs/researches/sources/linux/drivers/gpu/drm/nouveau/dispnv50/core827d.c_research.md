# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/core827d.c

## Purpose
This file defines the 827d display core function table by reusing 507d core mechanics with 827d head support.

## Important APIs/Data Structures
- `core827d` is a `struct nv50_core_func` using 507d init, notifier, caps, wait, and update helpers.
- It selects `head827d` while retaining 507d DAC, SOR, and PIOR output function tables.
- `core827d_new()` constructs the core through `core507d_new_()`.

## Control Flow
When selected by the class dispatcher, construction creates a core DMA channel with the 827d function table. Subsequent init/update/caps paths follow the 507d implementation, while head programming uses 827d-specific callbacks.

## Dependencies
It depends on `core.h` and `head.h` for common core helpers and the 827d head function table.

## Integration Points
`nv50_core_new()` selects this file for G82/GT200/GT214/GT206 style core channel classes. It participates in the same display commit flow as 507d with a changed head backend.

## Risks
The implementation assumes 507d notifier/update/caps method encoding remains valid for 827d-class hardware. Any 827d-specific output differences are not represented here.

## Test/Build Signals
Runtime signals include successful core channel allocation on 827d-class GPUs, working head programming through `head827d`, and successful display updates using inherited 507d methods.

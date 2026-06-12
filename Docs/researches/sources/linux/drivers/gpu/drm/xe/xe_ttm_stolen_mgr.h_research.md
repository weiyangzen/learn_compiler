# Research: sources/linux/drivers/gpu/drm/xe/xe_ttm_stolen_mgr.h

## Purpose
`xe_ttm_stolen_mgr.h` declares the stolen-memory manager API used by Xe memory-management code. It hides the private manager layout while exposing initialization and offset/bus-reservation helpers.

## Important APIs/Data Structures
The header forward-declares `struct xe_device`, `struct xe_bo`, and `struct ttm_resource`. It declares `xe_ttm_stolen_mgr_init()`, `xe_ttm_stolen_io_mem_reserve()`, `xe_ttm_stolen_cpu_access_needs_ggtt()`, `xe_ttm_stolen_io_offset()`, and `xe_ttm_stolen_gpu_offset()`.

## Control Flow
No control flow is defined in the header. It establishes the call surface for code that initializes stolen placement, checks CPU-access strategy, reserves TTM bus mappings, and converts BO/resource offsets.

## Dependencies
It includes `<linux/types.h>` for `u32` and `u64`. Implementation dependencies are intentionally kept out of the public header.

## Integration Points
Driver initialization calls `xe_ttm_stolen_mgr_init()`. BO mapping and placement code call the IO reservation/offset helpers. Page-table or GGTT paths can query the GPU stolen base.

## Risks
Callers must only use IO and GPU offset helpers after successful stolen manager initialization and only for resources placed in `XE_PL_STOLEN`. The header cannot enforce that precondition.

## Test/Build Signals
Compile-time signal is successful inclusion from BO/TTM code without leaking private manager internals. Runtime signal comes through the `.c` implementation’s stolen-memory initialization and mapping paths.

# Research: sources/linux/drivers/gpu/drm/gma500/gtt.h

## Purpose
This header defines the GMA500 GTT range descriptor and declares GTT management functions.

## Important APIs/Data Structures
`struct psb_gtt` stores GATT start, MMU GATT start, GTT MMIO start, physical GTT page-table start, page counts, and stolen-memory sizes. Declarations cover init/fini/resume, aperture resource allocation, PTE encoding, page insertion, and page removal.

## Control Flow
No runtime logic exists in the header.

## Dependencies
Includes DRM GEM types and forward-declares `struct drm_psb_private`. Function declarations also rely on Linux `struct resource` and `struct page` definitions from including contexts.

## Integration Points
Included by GEM and driver setup code that need to allocate GTT space or manipulate mappings. The `psb_gtt` structure is embedded in `drm_psb_private`.

## Risks
The comment notes cleanup is needed around psb device usage, indicating legacy coupling. Exposing raw GTT fields lets other code depend on hardware-specific address calculations.

## Test/Build Signals
Build signal is successful compilation of GEM/GTT users. Runtime signal is correct GEM offset allocation and mapping behavior through the declared functions.

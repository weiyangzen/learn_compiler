# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wndw.h

## Purpose
`wndw.h` declares the NV50 display window/plane object, its generation-specific function tables, common window helpers, legacy base/overlay helper prototypes, immediate-channel contracts, and generic window constructors.

## Important APIs/data structures
`struct nv50_wndw` stores the DRM plane, function tables, interlock data, context DMA cache, input LUT, normal window DMAC, immediate DMAC, and sync offsets. `struct nv50_wndw_func` defines acquire/release/prepare, sema, notifier, LUT, CSC, image, scale, blend, and update callbacks. `struct nv50_wimm_func` defines point and update callbacks for immediate channels.

## Control flow
The header does not execute logic, but it defines the callback contract used by `wndw.c`: common atomic code calculates state and calls generation callbacks to validate, program, clear, and update hardware channels.

## Dependencies
It includes `disp.h`, `atom.h`, and `lut.h`. It depends on DRM plane types and Nouveau display atom definitions pulled through those headers.

## Integration points
Legacy overlay files, immediate-channel files, common `wndw.c`, and head creation code all include this header. It also declares helper functions from base/cursor/window files outside or adjacent to this listed subset that are used by the overlay and window implementations.

## Risks
The function table is broad and mostly optional; common code checks many but not all callbacks before use. Adding a new window generation requires carefully matching callback availability with set/clear mask production in `wndw.c`.

## Test/build signals
Build signals include all generation window files matching prototypes. Runtime signals include correct notifier/semaphore lifecycle, LUT/CSC/image programming, blend support where exposed, and immediate point updates.

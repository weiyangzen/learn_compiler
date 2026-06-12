# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wndwc67e.c

## Purpose
- Defines the C67E display window function table and the small image-programming delta from C57E.
- Keeps the C57E LUT and CSC implementation while altering storage programming for the C67E class behavior.

## Important APIs/Data Structures
- `wndwc67e_image_set()` writes NVC57E-compatible present, size, storage, params, ISO DMA, offset, source, and output methods.
- `struct nv50_wndw_func wndwc67e` combines C37E base callbacks, C57E LUT/CSC callbacks, and the C67E image callback.
- `wndwc67e_new()` delegates object creation to `wndwc37e_new_()` with one head bit selected by `BIT(index >> 1)`.

## Control Flow
- Commit-time control flow is table-driven through the NV50 plane framework.
- The image path checks push space, emits present control, surface geometry, format/rounding controls, DMA context, offset, source crop, and destination size.
- Unlike C57E, storage only programs block height and does not send the memory-layout field.

## Dependencies
- Depends on `wndw.h`, `atom.h`, `nvif/pushc37b.h`, and `nvhw/class/clc57e.h` macros.
- Requires C37E and C57E helper symbols declared in the shared display-window headers.

## Integration Points
- Integrates C67E hardware into the same `nv50_wndw_func` callback contract used by adjacent window generations.
- Shares notifier reset/wait, ILUT identity, CSC, blend, clear, and update behavior with previous generation implementations.

## Risks
- Reusing NVC57E macros for C67E relies on class compatibility; any future header divergence would need careful audit.
- Omitting memory layout in storage is intentional for this path but risky if atomic state begins relying on that field.
- The same offset and pitch shift assumptions from C57E remain hardware-visible.

## Test/Build Signals
- Build catches callback signature drift and unresolved shared helper symbols.
- Runtime signals are successful plane updates on C67E hardware, correct scanout for supported layouts, and push-buffer completion without method faults.

# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/ovly.h

## Purpose
`ovly.h` declares the legacy overlay plane constructors and shared overlay callback helpers.

## Important APIs/data structures
It declares `ovly507e_new()`, `ovly507e_new_()`, `ovly507e_acquire()`, `ovly507e_release()`, `ovly507e_scale_set()`, `ovly827e_format[]`, `ovly827e_ntfy_reset()`, `ovly827e_ntfy_wait_begun()`, `ovly907e`, `ovly827e_new()`, `ovly907e_new()`, `ovly917e_new()`, and `nv50_ovly_new()`.

## Control flow
The header has no executable flow. It defines the shared overlay construction and function-table surface used by the generation files.

## Dependencies
It includes `wndw.h`, bringing in `struct nv50_wndw`, `struct nv50_wndw_atom`, and the window function table.

## Integration points
Used by `ovly.c`, all `ovly*` implementation files, and `head.c` for legacy overlay plane creation. It also provides shared notifier helpers from the 827E generation to later overlay tables.

## Risks
The shared `ovly507e_new_()` constructor is used by several generations with different formats and interlock bit layouts; signature or semantic changes affect all overlay variants.

## Test/build signals
Compile coverage validates declarations across overlay files. Runtime signals include successful overlay creation, supported format exposure, scaling, notifier wait/reset behavior, and position updates.

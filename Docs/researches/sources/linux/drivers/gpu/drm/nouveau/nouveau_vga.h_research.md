# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_vga.h

## Purpose
Declares the Nouveau VGA lifecycle hooks used by the main DRM device setup and teardown paths.

## Important APIs/data structures
The header exposes `nouveau_vga_init(struct nouveau_drm *)` and `nouveau_vga_fini(struct nouveau_drm *)`. It uses only the `nouveau_drm` driver object and has no additional data structures.

## Control flow
Callers initialize VGA arbitration/switcheroo registration after the DRM/NVIF device is ready and call fini during device cleanup to unregister those hooks.

## Dependencies
Depends on `struct nouveau_drm` being visible to including translation units through Nouveau driver headers.

## Integration points
Implemented by `nouveau_vga.c` and included by Nouveau device initialization code that owns global VGA resource registration.

## Risks
Because these declarations hide platform-specific switcheroo behavior, callers must pair init/fini exactly once per device. Missing fini can leave stale VGA or switcheroo client registrations.

## Test/build signals
Header build failures indicate declaration drift with `nouveau_vga.c` or missing Nouveau DRM type definitions.

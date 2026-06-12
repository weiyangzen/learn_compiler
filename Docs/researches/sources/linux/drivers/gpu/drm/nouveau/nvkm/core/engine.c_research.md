# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/engine.c

## Purpose
Provides common NVKM engine lifecycle wrappers on top of the subdevice framework.

## Important APIs/data structures
Exports engine ref/unref, reset, tile update, constructor/new helpers, and the `nvkm_engine` subdevice function table. Uses `struct nvkm_engine_func` callbacks for init/fini/preinit/oneinit/intr/info/tile/reset/chsw_load.

## Control flow
Engine lifecycle methods delegate to engine-specific callbacks when present. Init runs the engine callback then applies framebuffer tile state. Reset uses a custom reset or performs subdevice fini/init. Constructor initializes the subdevice, sets refcount to zero, applies config enable option, and initializes the engine lock.

## Dependencies
Depends on NVKM subdevice, device config options, framebuffer tile regions, and engine-specific function tables.

## Integration points
All NVKM engines use this as a base for lifecycle, interrupts, and user references.

## Risks
Disabled engines return `-ENODEV` during construction. Refcount-driven init/fini must match engine users or hardware may be powered down while still needed.

## Test/build signals
Runtime coverage includes engine probe enable/disable options, reset, interrupt routing, tile programming after framebuffer setup, and ref/unref behavior.

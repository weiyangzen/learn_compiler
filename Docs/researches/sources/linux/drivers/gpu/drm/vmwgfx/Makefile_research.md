# Research: sources/linux/drivers/gpu/drm/vmwgfx/Makefile

## Purpose
This Makefile declares the object list that forms the VMware virtual GPU DRM driver.

## Important APIs/data structures
- `vmwgfx-y` lists all compilation units linked into the composite `vmwgfx.o`.
- `obj-$(CONFIG_DRM_VMWGFX) := vmwgfx.o` ties the object to the Kconfig symbol.
- The object list covers execbuf handling, GMR/MOB memory, KMS, IRQs, overlay, fences, buffer objects, surfaces, shaders, command buffers, validation, GEM, VKMS integration, and cursor planes.

## Control flow
Kernel build control flow expands `vmwgfx-y` into component objects when `CONFIG_DRM_VMWGFX` is enabled. Disabled config skips the driver object entirely.

## Dependencies
The Makefile depends on Kbuild composite-object semantics and the helper subsystems selected in `Kconfig`, especially DRM core, TTM, KMS helpers, GEM, and dirty mapping helpers.

## Integration points
The listed objects include code that consumes the protocol and ABI headers under `device_include/`. The final `vmwgfx.o` is linked as a module or built-in according to `CONFIG_DRM_VMWGFX`.

## Risks
Adding a source file without updating `vmwgfx-y` leaves code unlinked. Removing or renaming objects requires synchronized changes here and in Kconfig-selected dependencies. The fixed object list makes optional feature slicing coarse.

## Test/build signals
Build signals are successful compilation of every `vmwgfx-y` member and successful final link of `vmwgfx.o`. Configuration with `CONFIG_DRM_VMWGFX=n` should omit the object.

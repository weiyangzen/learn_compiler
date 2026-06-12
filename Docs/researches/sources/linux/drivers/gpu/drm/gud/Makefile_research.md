# Research: sources/linux/drivers/gpu/drm/gud/Makefile

## Purpose

This Makefile describes how the GUD DRM driver is built. It combines the driver, pipe, and connector implementation objects into one `gud.o` module or built-in object controlled by `CONFIG_DRM_GUD`.

## Important APIs/Data Structures

- `gud-y := gud_drv.o gud_pipe.o gud_connector.o` defines the object list that forms the composite GUD driver.
- `obj-$(CONFIG_DRM_GUD) += gud.o` connects the composite object to the Kconfig symbol.

## Control Flow

There is no runtime control flow. During kernel build, kbuild evaluates `CONFIG_DRM_GUD`; when enabled, it compiles the three listed source files and links them into `gud.o`.

## Dependencies

This file depends on the `DRM_GUD` Kconfig symbol. The object list assumes that `gud_drv.c`, `gud_pipe.c`, and `gud_connector.c` provide all non-inline functions declared in `gud_internal.h`.

## Integration Points

- `gud_drv.o` provides USB probe/disconnect, DRM device setup, and exported internal USB helpers.
- `gud_pipe.o` provides atomic plane/CRTC callbacks and framebuffer flushing.
- `gud_connector.o` provides connector discovery, modes, properties, and backlight support.
- The resulting `gud.o` is the module named by the Kconfig help text.

## Risks

- Omitting any listed object would leave unresolved internal symbols or missing runtime features.
- Adding a new GUD source file requires updating this Makefile; otherwise the code will not be compiled.
- The single composite object means all internal symbols are linked together, so file-level ownership matters for avoiding duplicate definitions.

## Test/Build Signals

- Build signal: `make M=drivers/gpu/drm/gud` or a full kernel build with `CONFIG_DRM_GUD` compiles and links `gud.o`.
- Link signal: unresolved references to `gud_*` functions indicate a Makefile/object-list mismatch.

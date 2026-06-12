# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_ioctl.h

## Purpose
`nouveau_ioctl.h` declares Nouveau's normal and compat DRM ioctl dispatch functions.

## Important APIs/Data Structures
It exposes `nouveau_compat_ioctl()` and `nouveau_drm_ioctl()` with Linux `struct file`, ioctl command, and argument parameters.

## Control Flow
The header contains no executable flow. File operations and compat code include it to call the appropriate ioctl dispatcher.

## Dependencies
It depends on the kernel `struct file` declaration being available to including translation units and on DRM ioctl command conventions.

## Integration Points
`nouveau_ioc32.c` uses both declarations; the main DRM driver file is expected to define `nouveau_drm_ioctl()` and install these functions in file operations.

## Risks
The minimal header provides no type-level distinction between native and compat paths, so command/layout validation must live in the implementation.

## Test/Build Signals
Build success verifies that native and compat ioctl implementations match these prototypes. Runtime signals are ioctl dispatch through `/dev/dri/card*` reaching the right handler.

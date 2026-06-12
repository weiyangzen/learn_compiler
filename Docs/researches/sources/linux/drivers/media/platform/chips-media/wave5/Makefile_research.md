# Research: sources/linux/drivers/media/platform/chips-media/wave5/Makefile

## Purpose
The Wave5 `Makefile` defines how the driver is linked from its component objects.

## Important APIs/data structures
The Makefile exports one composite object: `wave5.o`, controlled by `CONFIG_VIDEO_WAVE_VPU`. Its object list is `wave5-hw.o`, `wave5-vpuapi.o`, `wave5-vdi.o`, `wave5-vpu-dec.o`, `wave5-vpu.o`, `wave5-vpu-enc.o`, and `wave5-helper.o`.

## Control flow
There is no runtime control flow. Build flow is Kbuild-driven: when the Kconfig symbol is enabled, Kbuild compiles the listed translation units and links them into the Wave5 built-in object or module.

## Dependencies
The object list shows the driver's internal layering: hardware backend, API wrapper, low-level VDI memory/register access, decoder front end, platform driver core, encoder front end, and shared helpers.

## Integration points
This file connects `CONFIG_VIDEO_WAVE_VPU` from Kconfig to the compiled Wave5 media driver. It also determines which source files share one module namespace and can call each other's non-static symbols.

## Risks
Missing an object here would produce unresolved symbols or absent functionality at runtime. Adding optional code without updating this object list would not be linked. The single composite module means decoder, encoder, hardware, and VDI changes are shipped together.

## Test/build signals
Successful `CONFIG_VIDEO_WAVE_VPU=m` builds should produce a `wave5` module containing all listed objects. Link failures are the primary signal for stale object lists or symbol mismatches.

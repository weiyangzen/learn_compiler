# Research: sources/linux/drivers/media/test-drivers/visl/Makefile

## Purpose
`visl/Makefile` defines the object composition for the Virtual Stateless Decoder Driver. It links core, video-device, decode, tracepoint, and optional debugfs objects into `visl.o`.

## Important APIs and Data Structures
The main build variable is `visl-y`, initially listing `visl-core.o`, `visl-video.o`, `visl-dec.o`, and `visl-trace-points.o`. When `CONFIG_VISL_DEBUGFS` is enabled, `visl-debugfs.o` is appended. `obj-$(CONFIG_VIDEO_VISL)` controls final linkage.

## Control Flow
Kbuild evaluates `CONFIG_VISL_DEBUGFS`, extends `visl-y` conditionally, then links `visl.o` if `CONFIG_VIDEO_VISL` is enabled. The object list mirrors the feature split configured by `visl/Kconfig`.

## Dependencies
This Makefile depends on `CONFIG_VIDEO_VISL` and `CONFIG_VISL_DEBUGFS`. It assumes all listed VISL source files are present elsewhere in the same directory, though this work item only includes the build metadata.

## Integration Points
It is the build glue between VISL Kconfig options and the driver implementation files. Tracepoints and debugfs are linked into the same module when selected.

## Risks
Object-list drift can cause missing symbols at link time or silently omit optional features. Debugfs conditionals must match Kconfig naming exactly or the debug object will not be built when requested.

## Test and Build Signals
Build tests should cover `VIDEO_VISL` disabled, built-in, and module configurations, plus `VISL_DEBUGFS` enabled and disabled. Link errors around debugfs or tracepoint symbols would point to this file or the corresponding object definitions.

# Research: sources/linux/drivers/media/platform/st/sti/delta/Kconfig

## Purpose
This Kconfig file declares the ST DELTA V4L2 decoder configuration options and the dependency chain that controls whether the decoder driver object is built.

## Important APIs/data structures
The relevant symbols are `VIDEO_STI_DELTA`, `VIDEO_STI_DELTA_MJPEG`, and hidden `VIDEO_STI_DELTA_DRIVER`. The driver depends on V4L2 mem2mem support, `VIDEO_DEV`, and `ARCH_STI || COMPILE_TEST`. The hidden driver symbol selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `RPMSG`.

## Control flow
Configuration flow is layered. Users select the umbrella DELTA option, then at least one codec option such as MJPEG. `VIDEO_STI_DELTA_DRIVER` becomes enabled when both the umbrella and MJPEG are active, causing the Makefile to build the `st-delta` module.

## Dependencies
This file depends on the kernel Kconfig system and media configuration symbols. The `RPMSG` select matches the IPC implementation in `delta-ipc.c`.

## Integration points
The Kconfig symbol names drive `drivers/media/platform/st/sti/delta/Makefile` object selection. The help text defines the user-visible module name `st-delta` and documents that codec support is required for the core driver to build.

## Risks
Because `VIDEO_STI_DELTA_DRIVER` depends on MJPEG, adding another decoder requires updating this dependency or the core may not build when only the new codec is selected. Missing selected dependencies would surface later as unresolved APIs for vb2, mem2mem, or rpmsg.

## Test/build signals
Build tests should verify `COMPILE_TEST=y` can enable the symbols, `VIDEO_STI_DELTA_MJPEG=y/m` pulls in `st-delta`, and disabling all codec options prevents an empty core driver build.

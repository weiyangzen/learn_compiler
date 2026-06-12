# Research: sources/linux/drivers/media/platform/st/sti/delta/Makefile

## Purpose
This Makefile assembles the ST DELTA decoder module from the core V4L2, memory, IPC, debug, and optional MJPEG codec source files.

## Important APIs/data structures
The main build target is `st-delta.o`, controlled by `CONFIG_VIDEO_STI_DELTA_DRIVER`. Core objects are `delta-v4l2.o`, `delta-mem.o`, `delta-ipc.o`, and `delta-debug.o`. `CONFIG_VIDEO_STI_DELTA_MJPEG` conditionally adds `delta-mjpeg-hdr.o` and `delta-mjpeg-dec.o`.

## Control flow
There is no runtime flow. Kbuild expands the selected configuration symbols into object lists and links them into the module named by the target.

## Dependencies
The file depends on Kbuild conventions and the Kconfig symbols declared in the same directory. It assumes codec objects provide any externally referenced decoder descriptors, such as the MJPEG decoder used by the V4L2 core.

## Integration points
This file connects `Kconfig` choices to the source-level integration in `delta-v4l2.c`, where the available decoder table includes the MJPEG backend when built.

## Risks
Object list drift is the primary risk. If a new codec is added to `delta-v4l2.c` but not conditionally linked here, builds will fail or the codec will be unavailable. If the core references MJPEG symbols while the Makefile omits them, unresolved symbols can occur.

## Test/build signals
The expected build signal is a `st-delta` module containing the four core objects plus MJPEG objects when `CONFIG_VIDEO_STI_DELTA_MJPEG` is enabled.

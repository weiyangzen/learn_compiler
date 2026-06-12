# Research: sources/linux/samples/vfio-mdev/Makefile

## Purpose
Build VFIO mediated device sample modules.

## Important APIs/Data Structures
Maps sample config symbols to `mtty.o`, `mdpy.o`, `mdpy-fb.o`, and `mbochs.o`.

## Control Flow
Kbuild includes each module object according to its `CONFIG_SAMPLE_VFIO_MDEV_*` symbol.

## Dependencies
Depends on VFIO mediated device infrastructure and per-sample subsystem requirements.

## Integration Points
Connects mediated device examples and the mdpy framebuffer consumer to the samples build.

## Risks
Only three files from this directory are in this work item, so `mtty` and `mdpy` behavior is outside this report set.

## Test/Build Signals
Successful build emits selected sample module objects.

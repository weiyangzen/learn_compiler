# Research: sources/linux/arch/sparc/video/video-common.c

## Purpose
Provides a small OF-based helper that decides whether a device corresponds to the primary firmware console-backed video device.

## Important APIs/Data Structures
- Exported helper: `video_is_primary_device(struct device *dev)`.

## Control Flow
- The function first honors `console_set_on_cmdline` by refusing firmware-derived primary selection when the user forced a console device.
- Otherwise it compares `dev->of_node` against `of_console_device` and returns true only for that exact node.

## Dependencies
- Depends on console core state and the Open Firmware device-node pointers tracked by SPARC platform code.

## Integration Points
- Used by SPARC video or framebuffer drivers that need to know whether they back the primary display selected by firmware.

## Risks
- The logic is intentionally narrow; if firmware console tracking changes elsewhere, callers may misidentify the primary display without this file changing.

## Test/Build Signals
- Runtime signal is correct primary-device selection in video drivers, especially when the console was not overridden on the kernel command line.

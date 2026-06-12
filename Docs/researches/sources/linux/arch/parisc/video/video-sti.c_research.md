# Research: sources/linux/arch/parisc/video/video-sti.c

## Purpose
This file exposes a small PA-RISC video helper that tells framebuffer and video drivers whether a given device should be treated as the primary display device.

## Important APIs / Data Structures
The only runtime API is `video_is_primary_device(struct device *dev)`, which queries the STI firmware abstraction through `sti_get_rom(0)` and compares the returned `sti_struct->dev` pointer against the supplied device. The function is exported with `EXPORT_SYMBOL`.

## Control Flow
The function first asks STI core for ROM slot 0. If no built-in graphics card is found, it returns `true` to allow any framebuffer driver to become the default. If STI data exists, it returns true only when the probed device matches the firmware-designated built-in device.

## Dependencies
It depends on `linux/module.h`, `video/sticore.h`, and `asm/video.h`. The actual STI ROM probing and `struct sti_struct` definition live outside this file.

## Integration Points
Other PA-RISC video or framebuffer drivers can call this exported symbol to decide whether they should register as the primary console/display path. It is therefore a small policy shim between STI firmware state and generic Linux device probing.

## Risks
The helper assumes slot 0 is the authoritative built-in STI device and that `sti->dev` remains a stable identity for comparison. If firmware probing is incomplete or multi-device STI setups behave differently, primary-device selection could be wrong.

## Test / Build Signals
Build success requires `CONFIG_STI_CORE` so that the file is compiled and linked. Runtime signals are correct console/default framebuffer selection on systems with and without a built-in STI device.

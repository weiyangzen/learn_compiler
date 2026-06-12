# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/Kbuild

## Purpose
Lists the Nouveau framebuffer subdevice translation units built into `nvkm-y`, including chipset FB constructors, RAM constructors, memory-type calculators, and the GSP-RM wrapper.

## Important APIs/Data Structures
- This file is build/declaration oriented and does not define runtime C symbols.

## Control Flow
There is no runtime control flow. Kbuild evaluates each `nvkm-y += ...` line and links these objects into the Nouveau `nvkm` component when the driver is built.

## Dependencies
Local includes and kernel/Nouveau headers used here: none in this file.

## Integration Points
This file is the build graph for all listed `fb/*.c` implementations and also includes adjacent RAM helpers such as `ramnv50.o`, `sddr2.o`, and `sddr3.o` that the listed sources reference.

## Risks
A missing object breaks chipset selection at link or runtime, while a stale object name fails the kernel build. Because many files expose only one constructor, build omission can look like unsupported hardware rather than a local source bug.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.

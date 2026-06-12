# Research: sources/linux/drivers/video/fbdev/nvidia/Makefile

## Purpose
This Makefile defines how the NVIDIA fbdev driver is built by Kbuild. It turns the split NVIDIA source files into one composite object, `nvidiafb.o`, gated by framebuffer configuration symbols.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_FB_NVIDIA)`, `nvidiafb-y`, `nvidiafb-$(CONFIG_FB_NVIDIA_I2C)`, `nvidiafb-$(CONFIG_FB_NVIDIA_BACKLIGHT)`, and `nvidiafb-objs`. Core objects are `nvidia.o`, `nv_hw.o`, `nv_setup.o`, `nv_accel.o`, and `nv_of.o`; optional objects are `nv_i2c.o` and `nv_backlight.o`.

## Control Flow
Kbuild includes this file while descending through the fbdev tree. If `CONFIG_FB_NVIDIA` is enabled, it emits `nvidiafb.o`. Conditional assignments append I2C and backlight helpers only when their config symbols are selected. The final `nvidiafb-objs := $(nvidiafb-y)` line maps the composite object name to its member object list.

## Dependencies
The file depends on the kernel Kbuild composite-object convention. Its effective dependencies are the config symbols that decide whether the base driver and optional helpers are compiled.

## Integration Points
The Makefile links the source-level integration points declared in `nv_proto.h`: core driver code in `nvidia.c` calls setup, hardware, acceleration, EDID/Open Firmware, optional I2C, and optional backlight routines that are provided by the selected objects.

## Risks
Optional objects must align with the stub declarations in `nv_proto.h`; if the config symbols and prototypes diverge, callers may link incorrectly or silently use stubs. Because `nv_of.o` is always included in the core object list, its dependencies must be satisfiable for every `CONFIG_FB_NVIDIA` build.

## Test/Build Signals
A useful build signal is that `CONFIG_FB_NVIDIA=m` or built-in produces exactly one composite `nvidiafb` driver and links the optional `nv_i2c.o` or `nv_backlight.o` only when the matching symbols are enabled. Link failures around `nvidia_create_i2c_busses()` or `nvidia_bl_init()` would point to Makefile/config/prototype mismatch.

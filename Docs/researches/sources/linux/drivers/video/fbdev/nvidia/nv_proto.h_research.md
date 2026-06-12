# Research: sources/linux/drivers/video/fbdev/nvidia/nv_proto.h

## Purpose
`nv_proto.h` is the internal interface header for the split NVIDIA fbdev driver. It declares cross-file functions and provides compile-time stubs for optional I2C and backlight features.

## Important APIs/Data Structures
The header declares setup helpers from `nv_setup.c`, extended hardware state helpers from `nv_hw.c`, optional I2C helpers from `nv_i2c.c`, Open Firmware EDID probing from `nv_of.c`, acceleration functions from `nv_accel.c`, and optional backlight helpers from `nv_backlight.c`. It uses forward-visible types `struct nvidia_par`, `struct fb_info`, `struct _riva_hw_state`, `u8`, and `u32`.

## Control Flow
There is no runtime control flow in the header. At compile time, `CONFIG_FB_NVIDIA_I2C` decides whether I2C declarations or no-op/error stubs are visible, and `CONFIG_FB_NVIDIA_BACKLIGHT` decides whether backlight declarations or empty inline functions are used.

## Dependencies
This header depends on type definitions from `nv_type.h` and fbdev/kernel integer types being included by consumers. The optional stubs must match the real function signatures closely enough for shared call sites in `nvidia.c` and `nv_setup.c`.

## Integration Points
All NVIDIA C files include this header to avoid ad hoc extern declarations. It is the main contract that lets `nvidia.c` call setup, mode-state, acceleration, EDID, and backlight code while Kbuild conditionally includes optional objects.

## Risks
Signature drift between declarations and definitions would break the composite driver build. Stub behavior also shapes runtime fallback: disabled I2C always returns failure from `nvidia_probe_i2c_connector()`, so setup must rely on OF probing or defaults.

## Test/Build Signals
The strongest signals are successful builds across combinations of `CONFIG_FB_NVIDIA`, `CONFIG_FB_NVIDIA_I2C`, and `CONFIG_FB_NVIDIA_BACKLIGHT`. Runtime validation should include configurations with optional features disabled to confirm stubs preserve probe/remove paths.

# Research: sources/linux/drivers/video/fbdev/nvidia/nv_type.h

## Purpose
`nv_type.h` defines the private types, constants, and bitfield helpers shared by the NVIDIA fbdev driver. It is the central state schema for architecture selection, mode programming, I2C channels, saved register state, and per-device runtime data.

## Important APIs/Data Structures
Important constants include `NV_ARCH_04`, `NV_ARCH_10`, `NV_ARCH_20`, `NV_ARCH_30`, `NV_ARCH_40`, bitfield helper macros, and VGA register-count constants. `NVFBLayout` captures bpp/depth/display-width layout information. `struct nvidia_i2c_chan` represents one DDC channel. `RIVA_HW_STATE` stores generic VGA arrays plus many extended NVIDIA registers for PLLs, arbitration, cursor, scaling, dithering, CRTC ownership, panel timing, and control. `struct nvidia_par` stores saved/current states, PCI device, architecture/chipset, framebuffer sizes and offsets, display selection, acceleration/DMA state, write-combining cookie, I2C channels, and all mapped register-base pointers.

## Control Flow
There is no executable control flow. Runtime behavior arises from other files reading and mutating these structures across probe, setup, mode set, acceleration, suspend/resume, and removal.

## Dependencies
The header depends on fbdev, kernel integer types, I2C/i2c-algo-bit, and VGA state definitions. It is included by every NVIDIA implementation file and must remain compatible with their assumptions about field names and layout.

## Integration Points
`struct nvidia_par` is allocated as the private area of `fb_info` in `nvidiafb_probe()` and then shared by setup, hardware, acceleration, I2C, OF, backlight, and main fbdev operations. `RIVA_HW_STATE` is the handoff format between `nvidia.c` and `nv_hw.c`.

## Risks
The structure is broad and mutable, making implicit ordering dependencies easy to introduce. Register pointer fields are raw volatile IOMEM pointers with little type separation. Several integer size fields represent bytes, KiB, offsets, or register values, so unit confusion is a maintenance risk.

## Test/Build Signals
Build coverage across all NVIDIA objects validates type availability and field usage. Runtime validation is indirect: successful probe, mode switching, suspend/resume restore, acceleration, EDID, and backlight all exercise different parts of `struct nvidia_par` and `RIVA_HW_STATE`.

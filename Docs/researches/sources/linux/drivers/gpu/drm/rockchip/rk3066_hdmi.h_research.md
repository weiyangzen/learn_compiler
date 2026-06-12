# Research: sources/linux/drivers/gpu/drm/rockchip/rk3066_hdmi.h

## Purpose
This header defines RK3066 HDMI GRF bits, DDC constants, audio N values, HDMI register offsets, and bit-field values consumed by `rk3066_hdmi.c`.

## Important APIs/data structures
The file has no functions or structs. It defines `GRF_SOC_CON0` and `HDMI_VIDEO_SEL` for VOP routing, DDC/EDID constants such as `DDC_SEGMENT_ADDR` and `HDMI_SCL_RATE`, register offsets for system control, audio, video timing, infoframe buffers, DDC, interrupts, HDCP, and HPD status, and an anonymous enum of masks/values for power modes, audio format/rate, video format/depth, infoframe indexes, interrupt bits, HDMI mode, and HPD/MSENS status.

## Control flow
The header has no executable flow. Its constants drive register reads/writes, masking, and mode decisions in the RK3066 HDMI implementation.

## Dependencies
It relies on Linux `BIT()` being available through users that include it. The values are hardware-specific and depend on the RK3066 HDMI register map.

## Integration points
`rk3066_hdmi.c` includes this header for every register access, power transition, DDC transfer, interrupt parse, timing setup, and infoframe operation. The GRF definitions integrate HDMI output selection with the Rockchip display controller routing.

## Risks
Any incorrect offset or mask causes silent hardware misprogramming. The header mixes byte-oriented register offsets with relaxed 32-bit MMIO access in the implementation, so register spacing assumptions are important. Audio constants are defined even though the current implementation focuses primarily on video/DDC.

## Test/build signals
Compile success validates symbol availability to `rk3066_hdmi.c`. Hardware tests should verify power mode changes, HPD interrupt bits, EDID transfer registers, timing registers, and HDMI/DVI mode bits behave as expected.

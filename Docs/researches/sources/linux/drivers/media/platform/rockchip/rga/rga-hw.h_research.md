# Research: sources/linux/drivers/media/platform/rockchip/rga/rga-hw.h

## Purpose
`rga-hw.h` defines Rockchip RGA hardware limits, register offsets, register values, color format constants, and bitfield unions used to compose the command buffer.

## Important APIs/Data Structures
Important constants include `RGA_CMDBUF_SIZE`, width/height min/max/defaults, timeout, core register offsets, command-buffer register range, color format IDs, color swap modes, CSC modes, rotation/mirror modes, scaling modes, alpha modes, and helper macros `RGA_COLOR_FMT_IS_YUV()` and `RGA_COLOR_FMT_IS_RGB()`. Unions model command registers such as `rga_mode_ctrl`, `rga_src_info`, `rga_src_vir_info`, `rga_src_act_info`, scaling factors, destination info/stride/active size, and alpha/fading/pattern controls.

## Control Flow
The header has no executable flow. It controls hardware programming indirectly by determining how `rga-hw.c` packs values into the command buffer and MMIO registers.

## Dependencies
It uses plain integer bitfields and macro definitions. Consumers include `rga-hw.c`, `rga.c`, and `rga-buf.c` for limits and format interpretation.

## Integration Points
RGA format definitions in `rga.c` map V4L2 FourCC values to `RGA_COLOR_FMT_*` and swap constants from this header. Hardware command setup writes unions declared here into the command buffer.

## Risks
Bitfield layout is compiler- and endian-sensitive in kernel C; this code assumes the layout matches the hardware command word packing. Incorrect register offsets, field widths, or command-buffer size can corrupt unrelated registers or produce wrong images.

## Test/Build Signals
Build coverage catches only syntax. Runtime tests should verify all supported formats, scaling, rotation, CSC, and alpha-disabled blit paths on actual RK3288/RK3399 RGA hardware or equivalent test platforms.

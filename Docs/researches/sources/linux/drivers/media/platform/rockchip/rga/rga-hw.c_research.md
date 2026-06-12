# Research: sources/linux/drivers/media/platform/rockchip/rga/rga-hw.c

## Purpose
`rga-hw.c` converts an active RGA context and source/destination buffers into a hardware command buffer, then starts the RGA engine. It programs MMU descriptor bases, format/color conversion, scaling, rotation, mirroring, source/destination offsets, and mode registers.

## Important APIs/Data Structures
The exported API is `rga_hw_start()`. Internal helpers include `rga_get_scaling()`, `rga_get_addr_offset()`, `rga_lookup_draw_pos()`, MMU base setters, `rga_cmd_set_trans_info()`, `rga_cmd_set_src_info()`, `rga_cmd_set_dst_info()`, `rga_cmd_set_mode()`, and `rga_cmd_set()`. It uses register unions and constants from `rga-hw.h`, plus `struct rga_ctx`, `struct rga_frame`, and `struct rga_vb_buffer` from `rga.h`.

## Control Flow
`rga_hw_start()` takes the current context from `rga->curr`, builds a zeroed command buffer, programs source/source1/destination MMU descriptor addresses, disables alpha blending, computes source and destination pixel offsets from crop/compose rectangles, configures formats, color swaps, CSC modes, mirror/rotation modes, scaling factors, virtual strides, and active dimensions, writes the command buffer base register, syncs it for DMA, and starts hardware through `RGA_SYS_CTRL`, `RGA_INT`, and `RGA_CMD_CTRL`.

## Dependencies
The file depends on runtime PM being active before hardware access, command buffer DMA memory allocated by `rga.c`, buffer descriptor addresses prepared by `rga-buf.c`, and register definitions from `rga-hw.h`.

## Integration Points
`rga.c` calls `rga_hw_start()` from the mem2mem `device_run` callback under `ctrl_lock`. Completion is handled by `rga_isr()` in `rga.c`. Format metadata from `rga.c` drives hardware format, swap, and subsampling math.

## Risks
Address-offset selection for rotation and mirroring is easy to break and can write outside the intended destination region. Scaling has hardware-version quirks for early versions. CSC mode is intentionally set only for RGB/YUV family transitions. Command buffer size and register indexing must remain synchronized with `RGA_CMDBUF_SIZE` and register offsets.

## Test/Build Signals
Build catches union/register symbol drift. Runtime validation should cover RGB-to-RGB blits, RGB/YUV CSC, crop/compose, each rotation angle, horizontal/vertical flips, up/down scaling, early hardware version paths, and interrupt completion.

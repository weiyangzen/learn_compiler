# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.c

## Purpose
This file implements MIPI-side Rockchip CIF capture for RK3568 VICAP. It defines supported MIPI output/input formats, RK3568 register layout and control-word generation, per-stream register access, ping-pong buffer address programming, stream enable/disable, crop setup, IRQ handling, and MIPI interface/stream registration.

## Important APIs/data structures
The exported API is `rkcif_mipi_register()`, `rkcif_mipi_unregister()`, `rkcif_mipi_isr()`, and `rkcif_rk3568_vicap_mipi_match_data`. `mipi_out_fmts` maps V4L2 pixel formats to media-bus codes, CSI-2 data types, packing mode, depth, and `enum rkcif_mipi_format_type`. `mipi_in_fmts` limits acceptable upstream media-bus codes. Register addressing uses `struct rkcif_mipi_match_data` block offsets and per-ID register tables.

## Control flow
Registration loops over `mipi_num`, initializes each `struct rkcif_interface` as MIPI, registers it as a subdev, then registers four stream video devices. Streaming looks up the active output format, computes line width and frame size, builds CTRL0 through the SoC callback, enables frame0/frame1 end interrupts for the stream ID, clears pending bits, writes ping-pong line widths and crop start, and enables capture. Stop disables stream CTRL0 and masks/clears per-stream frame interrupts. The ISR iterates MIPI interfaces and stream IDs, acknowledges pending interrupts, wakes a stopping stream, or advances the ping-pong buffer.

## Dependencies
This file depends on `rkcif-common.h` for core structures, `rkcif-regs.h` for register indices, `rkcif-interface.h` for subdevice registration, and `rkcif-stream.h` for stream registration and buffer rotation. It uses CSI-2 data type definitions from media headers.

## Integration points
`rkcif-dev.c` uses the exported match data and dispatches shared IRQs to `rkcif_mipi_isr()`. `rkcif-interface.c` applies per-stream crop through the MIPI `set_crop` callback. `rkcif-stream.c` calls the stream callbacks installed here.

## Risks
The local source includes a duplicated `.mbus_code` initializer in one RAW12 packed entry. The ISR assumes `rkcif->match_data->mipi` is valid before iterating, so callers must only dispatch it on devices with MIPI match data or ensure the function handles null match data elsewhere. Format support is broad for Bayer/RGB/YUV input but semiplanar MIPI format enum values exist without obvious table entries in this file.

## Test/build signals
Build should validate all initializer syntax and register-table indices. Runtime tests should cover all four virtual stream IDs, compact RAW10/RAW12 formats, crop writes, stop while waiting for frame-end, and interrupt masking/clearing per stream.

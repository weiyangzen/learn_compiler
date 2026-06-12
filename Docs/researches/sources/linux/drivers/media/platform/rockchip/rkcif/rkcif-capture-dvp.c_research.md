# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.c

## Purpose
This file implements Rockchip CIF DVP/parallel/BT.1120 capture support. It defines DVP input and output format tables, SoC-specific match data for PX30 VIP and RK3568 VICAP, DVP register access helpers, DMA buffer programming, stream start/stop, crop programming, IRQ handling, and registration of the DVP interface plus its video stream devices.

## Important APIs/data structures
Key exported APIs are `rkcif_dvp_register()`, `rkcif_dvp_unregister()`, and `rkcif_dvp_isr()`. The exported match data objects `rkcif_px30_vip_dvp_match_data` and `rkcif_rk3568_vicap_dvp_match_data` bind format tables, register offsets, scaler availability, ID support, and optional RK3568 GRF setup into `struct rkcif_match_data`. Format handling is table driven through `struct rkcif_input_fmt` and `struct rkcif_output_fmt`.

## Control flow
Registration initializes `rkcif->interfaces[RKCIF_DVP]`, registers the interface subdevice, performs optional GRF setup, then registers one stream or four ID streams depending on match data. Streaming programs source/output format bits, virtual line width, frame size, frame status, interrupt enables, scaler bypass bits when present, and capture control. Buffer programming writes ping-pong Y and UV addresses. IRQ handling checks frame-end status, clears interrupts, handles stop completion, detects bad frame dimensions from last-line/last-pixel registers, resets capture on bad frames, and advances buffers through `rkcif_stream_pingpong()`.

## Dependencies
This file depends on `rkcif-common.h` for device/interface/stream state, `rkcif-regs.h` for register indices and bit fields, `rkcif-interface.h` for format lookup and interface registration, and `rkcif-stream.h` for V4L2 stream registration and ping-pong buffer completion. It uses V4L2 fwnode/media/subdev APIs and `regmap_write()` for RK3568 GRF programming.

## Integration points
`rkcif-dev.c` calls the exported register/unregister/ISR functions. `rkcif-interface.c` invokes the DVP crop callback through `interface->set_crop`. `rkcif-stream.c` invokes DVP callbacks through `stream->queue_buffer`, `stream->start_streaming`, and `stream->stop_streaming`.

## Risks
The local source contains apparent duplicated opening braces in the input format arrays and a duplicated assignment in the scaler setup block; these are likely compile blockers in this snapshot. Runtime risks include single global DVP crop on DVP variants, bad-frame recovery that resets capture mid-stream, and reliance on last-line/last-pixel registers matching configured height.

## Test/build signals
Build coverage should compile with DVP-enabled match data for both PX30 and RK3568. Runtime validation should exercise YUV, RAW, BT.1120, crop, stop timeout path, bad-frame logging, and no-buffer dummy-buffer ping-pong behavior.

# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-4-7.c

## Purpose
This file implements Gen1 VFE 4.7 hardware operations. It is similar in structure to VFE 4.1 but uses the VFE 4.7 register map, UB sizing, word-per-line calculations, crossbar behavior, module controls, and QoS defaults.

## Important APIs/Data Structures
The exported `vfe_ops_4_7` table installs `vfe_ops_gen1_4_7`, shared Gen1 ISR ops, and shared Gen1 video ops. Notable callbacks include WM enable/frame-based/line-based programming, RDI bus connect/disconnect, xbar config, CAMIF config, demux/scale/crop/clamp, QoS, DS, CGC override, IRQ enable, halt request/clear, and violation read.

## Control Flow
The file resets VFE core/CAMIF/bus/register/PM blocks, then lets common Gen1 enable/disable logic call the local callback table. WM setup calculates word-per-line by pixel format or bytes-per-line, programs image/buffer sizes, framedrop/subsample, UB config, ping/pong addresses, and bus reload. Pixel path setup programs demux patterns from sink media-bus code, scaling from sink/compose rectangles, crop from crop rectangle, and module enable bits. The ISR decodes top status for reset, violation, halt, reg-update, SOF, composite done, and WM ping-pong done.

## Dependencies
It depends on Linux interrupt/MMIO/iopoll APIs and common CAMSS/VFE Gen1 functions and structures. It relies on V4L2 pixel formats, media-bus codes, and resource fields such as VBIF support and line counts.

## Integration Points
SoC resource tables select `vfe_ops_4_7`. The common VFE core supplies line format/crop/compose/output state, uses the installed Gen1 callback table during stream setup, and handles buffers through shared video ops and ISR ops.

## Risks
The packed word-per-line helpers are format-sensitive; unsupported or newly added formats can produce incorrect stride programming if not updated. Crossbar and RDI register programming depend on exact line id to hardware stream mapping. Many callbacks silently program defaults such as no DS or fixed QoS, which may not fit all derivatives.

## Test/Build Signals
Runtime tests should validate RDI and PIX capture, multi-plane NV12/NV16 crossbar behavior, scaler/crop dimensions, no bus overflow or violation logs, and successful CAMIF stop polling. Build signals include successful initialization of the full `vfe_hw_ops_gen1` table.

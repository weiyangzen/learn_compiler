# Research: sources/linux/drivers/media/platform/ti/davinci/vpif.c

## Purpose
This file implements the shared DaVinci VPIF hardware core. It owns the mapped VPIF register base, common mode/timing tables, register programming helpers exported to capture/display frontends, and the platform driver that can instantiate legacy capture/display platform devices from a device-tree VPIF node.

## Important APIs/Data Structures
`vpif_base` and `vpif_lock` are exported globals used by inline register helpers in `vpif.h`. `vpif_ch_params[]` describes supported HDTV and SDTV modes, including active dimensions, progressive/interlaced flag, Y/C muxing, EAV/SAV values, vertical timing lines, VBI support, standards, and DV timings. `struct vpif_registers` maps each of four VPIF channels to its control and timing registers. Exported functions include `vpif_set_video_params()`, `vpif_set_vbi_display_params()`, and `vpif_channel_getfid()`.

## Control Flow
`vpif_set_video_params()` writes horizontal/vertical mode registers for the requested channel and, for non-muxed Y/C modes, the paired channel. It then configures channel control bits such as progressive/interlaced mode, Y/C muxing, storage mode, data mode, polarity, data width, display pixel enable, and line pitch. The function returns how many channels are needed for the mode, which frontends store as `ycmux_mode`.

Probe maps the VPIF register resource, allocates driver data, enables runtime PM, and checks for a graph endpoint. Without endpoints it returns after initializing the core for older platform-data flows. With endpoints it obtains the IRQ and manually registers `vpif_capture` and `vpif_display` platform devices sharing that IRQ resource so their legacy platform drivers can bind.

## Dependencies
The file depends on Linux platform-device, OF graph, IRQ, runtime PM, spinlock, IO, and V4L2 DV timing APIs. It includes `vpif.h` for register offsets, channel constants, parameter structures, and inline bit helpers.

## Integration Points
Capture and display drivers call the exported register programming functions and use the exported base/lock through `vpif.h`. The platform driver matches `ti,da850-vpif`. Its DT endpoint compatibility path integrates modern device-tree description with older `vpif_capture` and `vpif_display` platform-driver frontends.

## Risks
The shared `vpif_base` global means only one VPIF instance is practically supported. Probe returns early when no endpoint is found after enabling runtime PM and allocating data, so remove must handle partially populated `struct vpif_data`. The static IRQ resource used for child devices is shared, so concurrent instances would conflict. Register programming assumes valid channel ids and mode-table values.

## Test/Build Signals
Build signals include exported symbol resolution for capture/display. Runtime signals include `vpif` platform probe, successful child platform device registration on DT systems with endpoints, valid `vpif_set_video_params()` return values of one or two channels, and correct field-id reads in capture/display IRQ handlers.

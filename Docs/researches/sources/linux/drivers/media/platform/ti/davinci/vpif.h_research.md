# Research: sources/linux/drivers/media/platform/ti/davinci/vpif.h

## Purpose
This header defines the DaVinci VPIF register map, inline register operations, channel enable/interrupt/address helpers, mode parameter structures, and exported function prototypes shared by VPIF core, capture, and display drivers.

## Important APIs/Data Structures
The header declares `vpif_base`, `vpif_lock`, `regr()`, and `regw()`. It defines all channel register offsets for channels 0-3, interrupt bits, control-register bit positions, VBI/HBI constants, and per-channel inline helpers such as `enable_channel0()`, `channel0_intr_enable()`, `ch0_set_video_buf_addr()`, `enable_channel2()`, `channel2_raw_enable()`, and `vpif_intr_status()`. `struct vpif_channel_config_params` captures mode timing and standards data. `struct vpif_video_params`, `struct vpif_vbi_params`, and `struct vpif_params` package interface, video, VBI, and raw data-size settings.

## Control Flow
The inline helpers perform direct register reads/writes for enable, interrupt masking, buffer address programming, clipping, and raw ancillary data enablement. `vpif_intr_status()` reads the shared status register, clears the channel bit, and returns whether the channel interrupted. The exported prototypes connect frontends to the core implementation in `vpif.c`.

## Dependencies
The file depends on Linux IO, V4L2 standard IDs, and `media/davinci/vpif_types.h` for interface and platform configuration types. It assumes `vpif_base` has been initialized by the shared core before any frontend streams.

## Integration Points
`vpif_capture.c` and `vpif_display.c` use the inline helpers to start/stop channels, enable IRQs, program DMA buffer addresses, and interpret field IDs. `vpif.c` provides the mode table and exported functions declared here.

## Risks
The register helpers are global and not instance-scoped. Many inline functions perform read-modify-write sequences; only interrupt enable helpers take `vpif_lock`, so other control updates rely on higher-level serialization. Several Y/C non-mux address helpers intentionally write chroma addresses to the paired channel, making channel pairing assumptions important.

## Test/Build Signals
Build signals include successful compilation of all VPIF files against this shared register API. Runtime signals include correct channel enable/disable behavior, interrupt status clearing, frame buffer address updates, and field ID synchronization in interlaced capture/display.

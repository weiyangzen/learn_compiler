# Research: sources/linux/drivers/staging/media/tegra-video/vi.h

## Purpose
Defines the common data model for Tegra VI capture devices, channels, buffers, image data types, video formats, and SoC-specific VI operation hooks.

## Important APIs/Data Structures
`struct tegra_vi_ops` provides callbacks for enable, syncpoint init/free, format alignment, queue setup, and streaming. `struct tegra_vi_soc` describes supported formats, default format, hardware revision, channel limits, max clock, and flip support. `struct tegra_vi_channel` stores one V4L2 video node, locks, pads, syncpoints, kthreads, vb2 queue, buffer lists, controls, format bitmaps, TPG mode, and flip state. `struct tegra_channel_buffer` wraps vb2 buffers and DMA addresses.

## Control Flow
The header defines state that `vi.c` initializes and SoC files consume during capture. Common code calls SoC ops through `tegra_vi_ops`, and SoC code updates per-channel buffers, syncpoints, and format geometry.

## Dependencies
Depends on host1x, Linux list/mutex/spinlock/wait primitives, V4L2 device/control/subdev/video types, media entities, videobuf2 V4L2, and CSI constants from `csi.h`.

## Integration Points
Shared by `vi.c`, `video.c`, `csi.c`, `tegra20.c`, and `tegra210.c`. It is the central contract between common V4L2 behavior and SoC register backends.

## Risks
Fixed arrays sized by `GANG_PORTS_MAX` require channel allocation to cap gang ports. Channel state spans interrupt/kthread/vb2 contexts, so locks must be followed exactly. Format bitmap size `MAX_FORMAT_NUM` must cover SoC format tables.

## Test/Build Signals
Build signals are structure-field and callback signature consistency across common and SoC files. Runtime signals are proper video node creation, buffer completion, syncpoint allocation/free, and format enumeration based on the declared structures.

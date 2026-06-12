# Research: sources/linux/drivers/staging/media/tegra-video/vi.c

## Purpose
Implements the common Tegra VI V4L2 video-node layer: vb2 queue operations, format negotiation, controls, media graph discovery, async subdevice binding, runtime PM, channel allocation, and host1x client registration.

## Important APIs/Data Structures
Externally used helpers include `tegra_channel_get_remote_csi_subdev()`, `tegra_channel_get_remote_source_subdev()`, `tegra_channel_set_stream()`, `tegra_channel_release_buffers()`, `tegra_channels_cleanup()`, `tegra_v4l2_nodes_setup_tpg()`, and `tegra_v4l2_nodes_cleanup_tpg()`. It defines the V4L2 ioctl table, file ops, vb2 queue ops, and async notifier callbacks.

## Control Flow
Probe maps VI registers, gets SoC data and clocks, populates child devices, enables runtime PM, optionally enables VI hardware, and registers as a host1x client. Host1x init allocates channels from DT or TPG, initializes video/vb2/control/media entities, and registers async graph notifiers for normal mode. When all subdevices bind, it registers the video device, creates media links, imports controls, initializes supported-format bitmaps, and attaches hostdata. Streaming is delegated to SoC VI ops through vb2 start/stop callbacks.

## Dependencies
Depends on host1x, runtime PM, clocks, OF graph/fwnode parsing, V4L2 subdev/device/ioctl/control APIs, media controller, videobuf2 DMA-contig, waitqueues/spinlocks/mutexes, and SoC ops from `vi.h`.

## Integration Points
Owns the capture endpoints consumed by userspace and links them to CSI or VIP bridge subdevices and remote sensors. It coordinates with `video.c` for aggregate media/V4L2 device lifetime and with SoC files for hardware-specific capture.

## Risks
Async graph parsing skips failed channels and can leave partial graphs. Format negotiation uses a temporary subdev state with a FIXME about internal API use. Video device lifetime is intentionally deferred until V4L2 release, so cleanup ordering matters. Queue-busy checks protect format and selection changes.

## Test/Build Signals
Key logs include failed vb2 queue init, media entity init, video registration, graph parsing/link creation, control setup, format bitmap init, missing ports nodes, invalid port numbers, runtime PM and clock errors.

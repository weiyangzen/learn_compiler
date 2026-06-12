# Research: sources/linux/drivers/staging/media/tegra-video/video.h

## Purpose
Declares the top-level Tegra video device container and cross-file entry points used by the host1x aggregate, VI, CSI, and VIP drivers.

## Important APIs/Data Structures
`struct tegra_video_device` contains the shared `v4l2_device`, `media_device`, and pointers to the active VI and CSI devices. It declares `tegra_v4l2_nodes_setup_tpg()`/`cleanup_tpg()` and the three platform driver symbols `tegra_vi_driver`, `tegra_vip_driver`, and `tegra_csi_driver`.

## Control Flow
The header has no runtime flow. `video.c` allocates the top-level container and registers the declared platform drivers; `vi.c` and `csi.c` attach their device pointers into the container during host1x client init.

## Dependencies
Depends on host1x, V4L2 device, media device, and `vi.h`, which in turn brings in shared VI/CSI types.

## Integration Points
Provides the narrow shared contract that keeps `video.c` independent of implementation details while still allowing TPG graph setup and platform driver registration.

## Risks
The `vi` and `csi` pointers are populated asynchronously by host1x client init; callers must check for NULL, as TPG setup does. Platform driver symbols must be linked into the same module.

## Test/Build Signals
Build failures around extern platform drivers or TPG helper declarations indicate object selection issues. Runtime success is the aggregate media device having both VI and CSI pointers before TPG node setup.

# Research: sources/linux/drivers/staging/media/tegra-video/tegra210.c

## Purpose
Provides Tegra210-specific VI and CSI backends, including VI_CSI register programming, capture kthreads, syncpoint sequencing, TPG programming, CSI error recovery, format tables, and SoC descriptors.

## Important APIs/Data Structures
Exports `tegra210_vi_soc` and `tegra210_csi_soc`. Implements `tegra210_vi_ops` for format alignment, syncpoint allocation, stream start/stop, and capture setup, plus `tegra210_csi_ops` for CSI port start/stop/error recovery. Defines `tegra210_tpg_frmrate_table` and the Tegra210 video format table.

## Control Flow
VI stream start creates start/finish capture kthreads, enables the upstream pipeline, programs VI_CSI image definition/size/data type/surfaces, and uses host1x syncpoints to wait for frame start and memory-write acknowledgment. Capture errors clear VI/CSI status, soft-reset VI_CSI, reprogram capture, and request CSI recovery. CSI stream start programs each active/ganged port's pixel parser, CIL timing, and optional TPG; stop disables the same blocks.

## Dependencies
Depends on host1x syncpoints, kthreads, MMIO, clock-derived settle timing from common CSI code, V4L2/vb2 state, and Tegra210-specific register offsets defined locally.

## Integration Points
Selected for `CONFIG_ARCH_TEGRA_210_SOC` and referenced by OF matches in `vi.c` and `csi.c`. It supplies the TPG timing data used by `csi.c` and the format capabilities used by `vi.c`.

## Risks
Gang-port capture splits image width across ports, so format size and word count must stay consistent. Syncpoint timeouts force recovery and buffer errors. NV16/planar surface programming and 64-byte alignment affect DMA correctness. TPG paths differ from external sensor paths.

## Test/Build Signals
Runtime signals include `TEGRA_VI_CSI_ERROR_STATUS`, `TEGRA_VI_CFG_VI_INCR_SYNCPT_ERROR`, frame-start/MW_ACK timeout behavior, buffer completion states, and successful TPG format/rate enumeration on Tegra210 builds.

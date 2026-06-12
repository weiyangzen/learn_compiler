# Research: sources/linux/drivers/staging/media/tegra-video/tegra20.c

## Purpose
Provides Tegra20/Tegra30-specific VI, CSI, MIPI calibration, VIP, register definitions, format tables, syncpoint handling, and capture programming for the common Tegra video framework.

## Important APIs/Data Structures
Exports SoC data objects `tegra20_vi_soc`, `tegra20_csi_soc`, `tegra30_csi_soc`, and `tegra20_vip_soc`. Implements `tegra20_vi_ops`, `tegra20_csi_ops`, `tegra20_mipi_ops`, and `tegra20_vip_ops`. Important internal helpers configure VI input/output formats, syncpoints, buffer addresses/strides, CSI pixel parser/CIL state, and VIP parallel input pin timing.

## Control Flow
Common VI code calls this backend to enable VI, align formats, initialize syncpoints, set queue offsets, start streaming, and stop streaming. Streaming configures camera/VI registers, starts the upstream pipeline, starts a capture kthread, programs buffers, waits on host1x syncpoints, completes vb2 buffers, and tears down on stop. CSI streaming configures pixel parser/CIL registers per port and supports MIPI pad calibration; VIP streaming programs parallel input active windows and pin polarity.

## Dependencies
Depends on host1x syncpoints, clocks, runtime PM, kthreads, MMIO, delays/polling, Tegra MIPI calibration, V4L2 media-bus formats, and the common `vi.h`/`vip.h`/`csi.h` structures.

## Integration Points
Selected by the local Makefile for Tegra2x and Tegra3x. Common `vi.c`, `csi.c`, and `vip.c` consume the exported SoC structures through OF match data for `nvidia,tegra20-*` and `nvidia,tegra30-csi` compatible devices.

## Risks
Large register tables encode SoC-specific bit layouts and must match hardware. Capture relies on syncpoint waits with fixed timeouts. Buffer offset handling for planar and flipped output is easy to misprogram. Tegra20 and Tegra30 share this file but differ in clock names and max CSI channels.

## Test/Build Signals
Runtime/build signals include syncpoint allocation failures, frame wait timeouts, failed upstream stream-on/off, CSI calibration failures, bad media-bus format mapping, and successful registration of Tegra20/Tegra30 VI/CSI/VIP SoC data.

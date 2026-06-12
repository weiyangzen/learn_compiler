# Research: sources/linux/drivers/staging/media/tegra-video/vip.h

## Purpose
Defines the Tegra VIP parallel-capture subdevice contract, including pad indexes, per-channel state, SoC ops, and the host1x VIP device container.

## Important APIs/Data Structures
Pad indexes are `TEGRA_VIP_PAD_SINK`, `TEGRA_VIP_PAD_SOURCE`, and `TEGRA_VIP_PADS_NUM`. `struct tegra_vip_channel` stores the V4L2 subdev, two media pads, and OF node. `struct tegra_vip_ops` supplies `vip_start_streaming()`. `struct tegra_vip_soc` wraps the ops. `struct tegra_vip` stores device, host1x client, SoC data, and the single channel.

## Control Flow
No executable flow; `vip.c` initializes the declared structures and calls SoC ops when stream-on reaches the VIP bridge.

## Dependencies
Depends on media entity, V4L2 async/subdev, host1x consumers through containing code, and Tegra20 SoC data under architecture guards.

## Integration Points
Shared by `vip.c` and `tegra20.c`. It lets the common VIP bridge call the Tegra20-specific parallel input register programming while presenting a V4L2 media entity to `vi.c`.

## Risks
The design models one VIP channel, so multi-channel parallel capture would require structural changes. Pad indexes must match media graph construction in `vip.c` and VI graph links.

## Test/Build Signals
Build signals include the availability of `tegra20_vip_soc` when Tegra2x/Tegra3x support is selected. Runtime signals are a two-pad VIP subdev and successful stream propagation through the VIP ops.

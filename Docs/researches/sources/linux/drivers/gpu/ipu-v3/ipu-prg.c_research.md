# Research: sources/linux/drivers/gpu/ipu-v3/ipu-prg.c

## Purpose
This file implements the i.MX6QP IPU Prefetch Resolve Gasket. PRG connects IPU display channels to PRE-resolved buffers, handles channel bypass/configuration, chooses PRE engines, programs stride/height/base address/AXI ID registers, and manages runtime power for PRG clocks.

## Important APIs/Data Structures
- `struct ipu_prg_channel` tracks whether a PRG channel is enabled and which PRE index it uses.
- `struct ipu_prg` stores list linkage, device, IPU id, MMIO registers, IPG/AXI clocks, IOMUXC GPR regmap, three PRE pointers, and three channel states.
- Global `ipu_prg_list` supports `ipu_prg_lookup_by_phandle()` from the IPU core.
- Exported APIs include `ipu_prg_max_active_channels()`, `ipu_prg_present()`, `ipu_prg_format_supported()`, `ipu_prg_enable()`, `ipu_prg_disable()`, `ipu_prg_channel_disable()`, `ipu_prg_channel_configure()`, and `ipu_prg_channel_configure_pending()`.
- `ipu_prg_drv` is a platform driver matching `fsl,imx6qp-prg` with runtime PM ops.

## Control Flow
Probe maps registers, gets clocks, obtains the IOMUXC GPR regmap, looks up three PREs by phandle, enables clocks, enables shadow mode, disables address thresholding, enables runtime PM, and adds the PRG to the global lookup list. The IPU core later finds it by phandle and stores it in `ipu->prg_priv`.

Display channel configuration maps fixed IPU channels to PRG channels: background sync to 0, foreground sync to 1, and DC sync to 2. If the channel is already enabled, configuration updates the assigned PRE. Otherwise, it allocates a PRE, configures PRE input/resolve state, powers PRG with runtime PM, writes stride/height/base address, rewrites `*eba` to the PRE IRAM buffer address, configures soft AXI ID, clears bypass, triggers register update, waits for both PRG buffers ready, releases runtime PM, and marks the channel enabled. Disable sets bypass, updates registers, releases the PRE, and clears enabled state.

## Dependencies
The file depends on DRM fourcc format info/modifiers, clocks, I/O polling, syscon/regmap for IOMUXC GPR5 mux control, platform/runtime PM, device-tree phandles, and PRE APIs from `ipu-pre.c`. It is included only in DRM builds.

## Integration Points
`ipu-common.c` looks up PRG for `fsl,imx6qp-ipu` and registers the PRG platform driver. CPMEM/image conversion logic is aware that PRG AXI snooping can collide with nonzero AXI IDs. DRM display code can call PRG channel configure/disable around scanout buffers with linear or Vivante modifiers.

## Risks
- Channel mapping is fixed and undocumented in the reference manual; using PRG with other IPU channels returns `-EINVAL`.
- PRE allocation for channels 1 and 2 rewrites IOMUXC GPR5 muxes and must avoid both muxes pointing at the same channel.
- `readl_poll_timeout()` return from buffer-ready wait is ignored, so timeout does not fail configuration.
- Configuration functions are explicitly not thread-safe and rely on serialized DRM atomic commit paths.
- `ipu_prg_format_supported()` accepts all single-plane formats for supported modifiers; format-specific PRE limitations rely on later `drm_format_info()` handling.
- Remove does not explicitly disable runtime PM or clocks, relying on driver/device lifecycle assumptions.

## Test/Build Signals
Build signals require `CONFIG_DRM` and successful linkage with `ipu-pre.o`. Runtime validation includes PRG probe after PRE phandles resolve, successful IPU core `fsl,prg` lookup, scanout with linear/tiled/super-tiled modifiers, correct update-pending behavior during atomic commits, no PRE allocation failures under the advertised active-channel count, and no display corruption after channel disable/reconfigure cycles.

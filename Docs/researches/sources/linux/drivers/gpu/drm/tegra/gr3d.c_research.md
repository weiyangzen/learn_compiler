# Research: sources/linux/drivers/gpu/drm/tegra/gr3d.c

## Purpose
`gr3d.c` is the Tegra 3D graphics platform and host1x client driver. It registers the 3D engine, manages SoC-specific clocks/resets/power domains, opens host1x channels, and provides address-register metadata for secure command submission.

## Important APIs/data structures
Private state is `struct gr3d`, which stores the DRM client, host1x channel, SoC data, bulk clocks, reset controls, optional PM domain list, and address-register bitmap. `struct gr3d_soc` records engine version plus expected clock/reset counts. Main callbacks include host1x init/exit, channel open/close, `gr3d_is_addr_reg()`, runtime PM operations, and platform probe/remove.

## Control flow
Probe obtains SoC match data, all clocks, reset controls, and power-domain setup, then initializes the host1x client and registers it. For older device trees without generic power domains, `gr3d_init_power()` powers up legacy Tegra powergates manually. Host1x init requests a channel and syncpoint, attaches IOMMU, and registers with Tegra DRM. Runtime resume acquires resets, enables clocks, deasserts resets, and configures autosuspend; suspend stops the channel, asserts resets, disables clocks, and releases resets.

## Dependencies
The file depends on host1x, Tegra DRM, Linux clocks/resets/runtime PM, PM domains, OPP, Tegra PMC powergate helpers, IOMMU attach, and register macros from `gr3d.h`.

## Integration points
Submissions use `tegra_drm_submit`. The firewall asks `gr3d_is_addr_reg()` whether command payloads must point to mapped BO ranges. `tegra_drm_register_client()` exposes the engine version and ops to the DRM device.

## Risks
The address register list is large and must match the GR3D class ABI. Power sequencing differs across Tegra20/30/114 and between legacy and generic PM domains, so regressions can appear only on specific SoCs or device-tree versions. Clock/reset count mismatches intentionally fail probe.

## Test/build signals
Build coverage is through Tegra DRM with GR3D enabled. Runtime signals include successful clock/reset acquisition, host1x registration, power-domain setup, runtime resume/suspend, and legal 3D job submission. Error logs point to failed channel, syncpoint, IOMMU, DRM client, clock, reset, or power-domain setup.

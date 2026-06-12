# Research: sources/linux/drivers/gpu/drm/tegra/gr2d.c

## Purpose
`gr2d.c` is the platform and host1x client driver for Tegra 2D graphics. It registers the 2D engine with Tegra DRM, manages clocks/resets/runtime PM, exposes a host1x channel and syncpoint, and supplies firewall metadata for address-register validation.

## Important APIs/data structures
Private state is `struct gr2d`, containing a `tegra_drm_client`, host1x channel, clock, reset array, SoC config, and bitmap of address registers. `struct gr2d_soc` stores the engine version. Client callbacks include `gr2d_init()`, `gr2d_exit()`, `gr2d_open_channel()`, `gr2d_close_channel()`, `gr2d_is_addr_reg()`, and `gr2d_is_valid_class()`.

## Control flow
Probe allocates state, reads SoC match data, gets clock and resets, initializes host1x client fields, initializes OPP data, registers with host1x, and fills the address-register bitmap. Host1x init requests a channel and syncpoint, attaches IOMMU, then registers with Tegra DRM. Runtime resume acquires/deasserts resets after enabling the clock. Runtime suspend stops the channel, releases resets, asserts only the memory-client reset where needed, and disables the clock.

## Dependencies
This file depends on host1x, Tegra DRM client registration, Linux clocks, resets, runtime PM, IOMMU attach, OPP setup, and register offsets from `gr2d.h`.

## Integration points
Userspace submits 2D jobs through `tegra_drm_submit` via `gr2d_ops`. The firewall calls `gr2d_is_addr_reg()` and `gr2d_is_valid_class()` to validate command streams for `HOST1X_CLASS_GR2D` and `HOST1X_CLASS_GR2D_SB`. Host1x scheduling uses the requested channel and syncpoint.

## Risks
Correct firewall behavior depends on the static `gr2d_addr_regs` list. Runtime suspend has SoC-specific reset handling to avoid wedging host1x command processing; changes to reset ordering are risky. Probe warns/fails if the primary GR2D reset is absent.

## Test/build signals
Signals include successful device-tree matching for Tegra20/30/114 compatibles, host1x client registration, IOMMU attach, runtime PM resume/suspend, and accepted legal 2D submissions. Logs for failed clock, reset, syncpoint, channel, or DRM client registration identify integration failures.

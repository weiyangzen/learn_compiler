# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-dsi-core.h

## Purpose

This header defines the shared Cadence DSI data model used by the core driver and SoC wrappers. It provides the bridge/host state structures, input and output descriptors, timing configuration container, and platform operation hooks.

## Important APIs/Data Structures

- `struct cdns_dsi_output` tracks the attached `mipi_dsi_device`, the downstream DRM bridge, and cached DPHY configuration options.
- `enum cdns_dsi_input_id` names possible hardware inputs: SDI, DPI, and DSC; the current core driver forces DPI.
- `struct cdns_dsi_cfg` stores converted horizontal DSI timings for front porch, sync active, back porch, active area, and total.
- `struct cdns_dsi_input` embeds the upstream DRM bridge and records which hardware input it represents.
- `struct cdns_dsi_platform_ops` lets wrappers provide `init`, `deinit`, `enable`, and `disable` callbacks.
- `struct cdns_dsi` embeds `mipi_dsi_host` and owns MMIO, clocks, reset, platform ops, bridge endpoints, FIFO depths, direct command completion, DPHY, and initialization flags.

## Control Flow

- The core driver allocates `struct cdns_dsi` with `devm_drm_bridge_alloc()` using `input.bridge` as the embedded bridge member.
- During probe, fields such as `regs`, clocks, reset, FIFO depths, DPHY, platform ops, and `base.ops` are initialized.
- During DSI peripheral attach, `output.dev` and `output.bridge` are populated and `input.bridge` is registered.
- During atomic enable/check, `output.phy_opts` is updated and the `link_initialized`/`phy_initialized` flags prevent duplicate hardware setup.
- Platform wrappers receive the `struct cdns_dsi *` and may populate SoC-specific fields such as `j721e_regs`.

## Dependencies

- DRM bridge and MIPI DSI framework headers.
- Linux completion and PHY configuration types.
- Forward declarations for clocks and reset controls.
- Conditional `j721e_regs` storage depends on `CONFIG_DRM_CDNS_DSI_J721E`.

## Integration Points

- `cdns-dsi-core.c` consumes every public type here for core bridge and host operation.
- `cdns-dsi-j721e.c` exports a `struct cdns_dsi_platform_ops` instance matching this hook contract.
- Downstream DSI devices interact indirectly through `base` and update `output`.
- The generic PHY subsystem receives `output.phy_opts` as MIPI DPHY configuration.

## Risks

- `struct cdns_dsi` blends host, bridge, platform, and hardware state; partial initialization can leave later paths depending on NULL clocks, PHY, or output bridge data.
- The conditional `j721e_regs` field means wrappers and core data layout depend on matching Kconfig.
- `link_initialized` and `phy_initialized` are software state flags only; they must stay synchronized with runtime PM and disable paths.
- The platform op contract assumes wrappers do not outlive or bypass core clock/runtime PM sequencing.

## Test/Build Signals

- Successful builds with and without `CONFIG_DRM_CDNS_DSI_J721E` verify the conditional field and external platform ops.
- Probe and attach coverage should populate `struct cdns_dsi_output` before bridge enable paths run.
- Atomic modeset tests should confirm `phy_opts`, `link_initialized`, and `phy_initialized` transition as expected.

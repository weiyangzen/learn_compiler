# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-tx.c

## Purpose

This file implements the i.MX8MP HDMI transmitter wrapper around the Synopsys DW HDMI bridge. It supplies i.MX8MP-specific mode validation, PHY operations, optional component binding for audio, and platform driver lifecycle.

## Important APIs/Data Structures

- `struct imx8mp_hdmi` stores DW HDMI platform data, the probed `dw_hdmi` handle, and pixel clock.
- `imx8mp_hdmi_mode_valid()` enforces clock range, pixel-clock generator tolerance, and rejects double-clocked/interlaced modes.
- `imx8mp_hdmi_phy_ops` supplies no-op init/disable plus HPD setup/read/update through DW HDMI PHY helpers.
- `imx8mp_dw_hdmi_ops` is the component master bind/unbind table used when the optional PAI component exists.

## Control Flow

- Probe allocates state, gets the `"pix"` clock, fills DW HDMI platform data with mode validation, PHY ops/name, private data, and vendor PHY forcing.
- If graph port 2 has no remote node, probe calls `dw_hdmi_probe()` directly.
- If graph port 2 exists, probe adds a component match for that remote node and registers as a component master; bind first binds all components, then probes DW HDMI with augmented platform data.
- Remove mirrors the probe path: component master deletion when a remote component exists, otherwise direct `dw_hdmi_remove()`.
- System resume calls `dw_hdmi_resume()`.

## Dependencies

- Synopsys DW HDMI bridge API.
- Linux clocks, component framework, OF graph matching, platform device, module infrastructure.
- DRM mode and OF helpers.
- Optional companion component from `imx8mp-hdmi-pai.c`.

## Integration Points

- Device tree compatible is `fsl,imx8mp-hdmi-tx`.
- The optional port 2 remote node represents the HDMI PAI audio component.
- The PHY name is `"SAMSUNG HDMI TX PHY"` and PHY HPD handling is delegated to DW HDMI gen1 helpers.
- Kconfig selects `DRM_DW_HDMI` and implies companion PAI/PVI and HDMI PHY support.

## Risks

- Mode validation depends on `clk_round_rate()` tolerance; clock drivers with coarse rounding will reject otherwise valid modes.
- Direct and component-probed paths must remain equivalent except for audio component augmentation.
- PHY init/disable are no-ops because power management is delegated, so changes in PHY driver expectations could require updates here.
- Resume assumes `hdmi->dw_hdmi` is valid; failure paths must avoid partially initialized suspend hooks.

## Test/Build Signals

- Build requires `CONFIG_DRM_IMX8MP_DW_HDMI_BRIDGE` and DW HDMI support.
- Probe should work both with and without a port 2 PAI component.
- Mode validation tests should cover low clock, high clock, rounded-rate tolerance, double-clocked modes, and interlaced modes.
- Suspend/resume should verify `dw_hdmi_resume()` restores HPD/display behavior.

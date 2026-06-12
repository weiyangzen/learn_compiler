# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-pai.c

## Purpose

This file implements the i.MX8MP HDMI Parallel Audio Interface companion for the DW HDMI bridge. It registers as a component, maps the PAI register block, and installs audio enable/disable callbacks into `dw_hdmi_plat_data`.

## Important APIs/Data Structures

- `struct imx8mp_hdmi_pai` stores the MMIO regmap and device pointer.
- Register macros describe control, watermark/channel count, and IEC60958 field-selection registers.
- `imx8mp_hdmi_pai_enable()` programs channel watermarks, channel count, IEC958 or PCM field mapping, and starts PAI.
- `imx8mp_hdmi_pai_disable()` stops PAI and releases runtime PM.
- `imx8mp_hdmi_pai_bind()` initializes regmap and fills `dw_hdmi_plat_data` audio callbacks.

## Control Flow

- Platform probe calls `component_add()`.
- When the HDMI master binds components, `imx8mp_hdmi_pai_bind()` allocates state, maps resource 0, initializes an MMIO regmap clocked by `"apb"`, stores audio callbacks and private data in DW HDMI platform data, and enables runtime PM.
- DW HDMI audio enable resumes runtime PM, writes extended control with watermarks and channel count, selects IEC958 subframe fields or PCM sample bits, then sets the enable bit.
- DW HDMI audio disable clears the enable bit and runtime-suspends the component.
- Remove unregisters the component.

## Dependencies

- Linux component framework, platform device, OF platform, regmap MMIO, runtime PM, and bitfield helpers.
- DW HDMI bridge API and ALSA IEC958 subframe bit definitions.
- The i.MX8MP HDMI TX master can bind this component through its OF graph.

## Integration Points

- Device tree compatible is `fsl,imx8mp-hdmi-pai`.
- `imx8mp-hdmi-tx.c` can bind this component and passes `dw_hdmi_plat_data` as component data.
- DW HDMI uses `enable_audio`, `disable_audio`, and `priv_audio` fields populated here.

## Risks

- Runtime PM resume failure in audio enable silently returns without notifying DW HDMI.
- PCM width handling assumes only 24-bit and 32-bit inputs; other widths would program unexpected `D_SEL` values.
- The channel count macro expects the caller's channel argument to be valid and nonzero.
- The component has no unbind callback, relying on devm cleanup and component removal.

## Test/Build Signals

- Build requires `CONFIG_DRM_IMX8MP_HDMI_PAI`, `DRM_DW_HDMI`, REGMAP, and MMIO regmap support.
- Component binding should populate DW HDMI audio callbacks before HDMI audio startup.
- Runtime audio tests should cover IEC958 and PCM 24/32-bit paths plus PM get/put balance.

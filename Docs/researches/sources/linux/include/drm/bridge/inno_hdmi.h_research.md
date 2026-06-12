# Research: sources/linux/include/drm/bridge/inno_hdmi.h

## Purpose
This header declares the platform contract for the Innosilicon HDMI bridge used by Rockchip-style DRM glue. It lets platform code supply PHY configuration tables and an optional enable hook.

## Important APIs/data structures
- `struct inno_hdmi_plat_ops` currently exposes an `enable()` callback receiving the device and selected display mode.
- `struct inno_hdmi_phy_config` maps a pixel clock to PHY pre-emphasis and voltage-level-control values.
- `struct inno_hdmi_plat_data` carries platform ops, PHY config table, and default PHY config.
- `inno_hdmi_bind()` binds the bridge to a DRM encoder and returns an opaque `struct inno_hdmi *`.

## Control flow
The platform driver provides `inno_hdmi_plat_data` and calls `inno_hdmi_bind()` during component or encoder setup. During mode enable, the common bridge can choose a PHY config based on pixel clock and call the platform `enable()` hook.

## Dependencies
The header includes Linux types and forward declares device, encoder, display mode, and the opaque Inno HDMI object. It depends on DRM encoder/mode concepts without including their full definitions.

## Integration points
It integrates SoC-specific HDMI glue, DRM encoder/bridge setup, and PHY tuning. The pixel-clock keyed table is the main hardware-specific integration point.

## Risks
The PHY configuration arrays have no size field in this header, so implementation/caller conventions must define termination or length. A missing default config can leave unsupported pixel clocks ambiguous. The single platform callback keeps the interface small but places sequencing responsibility in the implementation.

## Test/build signals
Build signals are successful compilation of Inno HDMI glue and implementation symbols. Runtime signals include bridge bind, valid mode enable, correct PHY table selection for pixel clock, and visible HDMI output with expected signal integrity.

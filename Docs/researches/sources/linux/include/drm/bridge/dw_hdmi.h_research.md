# Research: sources/linux/include/drm/bridge/dw_hdmi.h

## Purpose
This header defines the public platform contract for the Synopsys DesignWare HDMI bridge. It lets SoC glue drivers bind/probe the common DW HDMI bridge, describe supported PHY/audio behavior, and drive audio, HPD, RX sense, SCDC high-TMDS ratio, and PHY helper operations without exposing the private bridge implementation.

## Important APIs/data structures
- `enum dw_hdmi_phy_type` identifies Synopsys and vendor PHY variants.
- `struct dw_hdmi_mpll_config`, `struct dw_hdmi_curr_ctrl`, and `struct dw_hdmi_phy_config` describe pixel-clock keyed Synopsys PHY tuning tables.
- `struct dw_hdmi_phy_ops` is the vendor PHY callback table for init, disable, HPD read/update, and HPD setup.
- `struct dw_hdmi_plat_data` is the main integration object. It carries a `regmap`, output port, input bus encoding, YCbCr 4:2:0 policy, mode validation callback, optional audio callbacks, vendor PHY callbacks/data, Synopsys PHY tables, a `configure_phy` hook, and a CEC disable flag.
- Lifecycle entry points are `dw_hdmi_probe()`, `dw_hdmi_remove()`, `dw_hdmi_bind()`, and `dw_hdmi_unbind()`.
- Runtime helpers include `dw_hdmi_resume()`, `dw_hdmi_setup_rx_sense()`, `dw_hdmi_set_plugged_cb()`, HDMI audio setters, audio enable/disable, PHY I2C writes, gen1/gen2 PHY reset/power helpers, HPD helpers, `dw_hdmi_bus_fmt_is_420()`, and `dw_hdmi_to_plat_data()`.

## Control flow
The expected flow is that a platform driver fills `dw_hdmi_plat_data`, then calls `dw_hdmi_probe()` or `dw_hdmi_bind()` with a platform device and encoder. During mode validation/configuration, the common DW HDMI bridge calls the platform `mode_valid`, `configure_phy`, audio, and PHY callbacks as needed. HPD and RX sense state can be refreshed through the exported HPD helpers, while audio state is programmed by first setting sample attributes and then calling `dw_hdmi_audio_enable()`.

## Dependencies
The header includes `<sound/hdmi-codec.h>` for the audio plugged callback type and forward declares DRM display, encoder, platform, and bridge-private types. It also references DRM mode status, connector status, display information, display modes, and `regmap`/integer types supplied by other included kernel headers in users.

## Integration points
SoC HDMI glue drivers provide `dw_hdmi_plat_data`; HDMI codec users consume the audio controls; DRM bridge/encoder setup consumes the bind/probe APIs; PHY drivers integrate through `dw_hdmi_phy_ops`; CEC integration can be suppressed with `disable_cec`. The long input-format documentation connects this bridge to V4L2 media bus formats and YCbCr encoding choices.

## Risks
The platform data mixes optional callbacks, clock tables, and feature flags; missing or inconsistent fields can fail only at runtime. Pixel-clock keyed PHY tables must match hardware limits. Bus format and 4:2:0 capability decisions affect atomic mode selection. The header exposes raw PHY I2C helpers, so callers must preserve sequencing and register semantics from the implementation.

## Test/build signals
Build coverage comes from drivers including this header and linking against the DW HDMI bridge implementation. Useful runtime signals are successful bridge bind/probe, valid mode rejection/acceptance, HPD transitions, audio plug notifications, correct SCDC high-TMDS behavior for HDMI 2.0 modes, and PHY reset/power sequencing across suspend/resume.

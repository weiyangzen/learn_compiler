# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.c

## Purpose
`dw-hdmi-qp.c` is a shared bridge library for the Synopsys DesignWare HDMI QP transmitter. It provides HDMI bridge callbacks, DDC I2C, HDMI infoframe packet programming, HDMI audio hooks, optional CEC adapter hooks, interrupt handling, and bind/suspend/resume entry points for platform drivers.

## Important APIs/Data Structures
- `struct dw_hdmi_qp` embeds `drm_bridge`, device/regmap state, internal DDC adapter, optional CEC state, platform PHY ops/data, reference clock rate, main IRQ, TMDS character rate, and `no_hpd`.
- `struct dw_hdmi_qp_i2c` wraps an `i2c_adapter`, transfer lock, completion, interrupt status, current slave register, and segment-state flags.
- Optional `struct dw_hdmi_qp_cec` stores connector, IRQ, logical-address bitmap, RX message, and TX/RX completion flags.
- `common_tmds_n_table[]` and `common_tmds_cts_table[]` provide precomputed HDMI audio clock recovery values.
- Exported `dw_hdmi_qp_bind()`, `dw_hdmi_qp_suspend()`, and `dw_hdmi_qp_resume()` are the library's platform-facing APIs.

## Control Flow
`dw_hdmi_qp_bind()` validates platform PHY ops, allocates the bridge, maps and regmaps registers, stores PHY data and reference clock, initializes hardware, requests the main IRQ, creates the DDC adapter, fills DRM bridge HDMI/audio/EDID/detect metadata, optionally enables CEC bridge ops when a CEC IRQ exists, registers the bridge, and attaches it to the encoder. Hardware init masks interrupts, configures the timer base and I2C master, clears I2C interrupt state, and lets the PHY set up HPD when available.

The internal I2C adapter serializes transfers, rejects DDC/CI, supports segment-pointer based EDID reads, programs slave/register addresses, waits for I2C completion interrupts, handles NACK/timeouts, and returns standard I2C transfer counts. Atomic enable chooses HDMI or DVI mode from connector state, records TMDS rate, initializes the PHY, bypasses HDCP2, sets link mode, and asks DRM HDMI helpers to update infoframes. Atomic disable clears TMDS rate and disables the PHY. Detect uses PHY HPD unless `no-hpd` forces EDID probing. TMDS validation caps rates above HDMI 1.4's 340 MHz limit. Infoframe callbacks clear, pack, write, and enable AVI, VSI, HDR DRM, SPD, and audio packet scheduler bits.

Audio callbacks configure the I2S audio path, lane enables, ASP/HBR format, channel status, CTS/N values, and audio infoframe state. Optional QP CEC callbacks initialize the CEC IRQ, enable/disable CEC clocks/interrupts, program logical addresses, transmit messages, and report hardirq-collected TX/RX events through DRM HDMI CEC helper callbacks.

## Dependencies
The file depends on Linux regmap, I2C adapter, IRQ, completion, mutex, OF/device property, HDMI definitions, and media CEC types. DRM dependencies include bridge core, atomic helpers, connector HDMI state/helper APIs, HDMI infoframe helpers, EDID helpers, and optional DRM HDMI CEC helpers. It also consumes `struct dw_hdmi_qp_plat_data` and PHY op contracts from the public DW-HDMI-QP bridge header plus register definitions from `dw-hdmi-qp.h`.

## Integration Points
Platform-specific QP HDMI drivers call `dw_hdmi_qp_bind()` with a platform device, encoder, PHY ops, IRQs, supported formats, and max bpc. The library exposes a DRM HDMI-A connector bridge with DDC, HDMI infoframe, audio, HDR/SPD infoframe, and optional HPD/CEC ops. ASoC HDMI codec integration uses bridge HDMI audio fields such as max I2S channels, audio device, and DAI port.

## Risks
The TMDS validation explicitly rejects rates above 340 MHz and includes a TODO for `no-hpd` scrambling restrictions, so HDMI 2.x/FRL-like modes are not generally enabled here despite many QP registers being defined. I2C transfer support is intentionally limited and blacklists DDC/CI. Audio prepare requires a valid `tmds_char_rate`, so DVI/no-mode paths reject audio. CEC support is compile-time optional and also requires a platform CEC IRQ. Correct behavior depends heavily on platform PHY ops for init, disable, HPD, and optional HPD setup.

## Test/Build Signals
Build signals require `CONFIG_DRM_DW_HDMI_QP` and, for CEC sections, `CONFIG_DRM_DW_HDMI_QP_CEC`. Runtime signals include DDC EDID reads through the internal I2C adapter, HPD versus `no-hpd` detection, bridge attach, PHY init/disable callbacks, HDMI/DVI mode selection, infoframe programming, audio startup/prepare/shutdown, I2C timeout/NACK handling, and optional CEC transmit/receive IRQ behavior. Suspend/resume should disable/reinitialize the main IRQ path.

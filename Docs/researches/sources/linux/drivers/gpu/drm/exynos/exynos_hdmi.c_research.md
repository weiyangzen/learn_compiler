# Research: sources/linux/drivers/gpu/drm/exynos/exynos_hdmi.c

## Purpose
`exynos_hdmi.c` implements the Exynos HDMI encoder, connector, PHY setup, hotplug handling, mode programming, and HDMI audio codec integration. It supports multiple HDMI hardware generations through register remapping, PHY configuration tables, clock topology data, and device-tree match data.

## Important APIs and Data Structures
- `struct hdmi_context` owns encoder/connector state, MMIO bases, DDC adapter, HPD GPIO/IRQ, bridge, CEC notifier, clocks, regulators, PHY access, runtime power state, mutex, and audio state.
- `struct hdmi_driver_data` selects HDMI type, PHY config table, APB-vs-I2C PHY access, sysreg use, clock gates, and clock muxes.
- `hdmi_create_connector()`, `hdmi_get_modes()`, `hdmi_mode_valid()`, and `hdmi_mode_fixup()` implement connector/mode behavior.
- `hdmiphy_enable()`, `hdmiphy_disable()`, `hdmiphy_conf_apply()`, and `hdmi_conf_apply()` perform power and register programming.
- `audio_codec_ops` exposes HDMI I2S audio configuration, mute, shutdown, and ELD reads.

## Control Flow
Probe allocates context, loads match data, initializes resources such as HPD GPIO, clocks, regulators, bridge, HDMI MMIO, DDC adapter, PHY access path, IRQ, syscon regmaps, optional regulator, runtime PM, audio infoframe defaults, HDMI codec platform device, and component registration. Bind initializes a TMDS encoder, attaches helper functions, selects HDMI CRTCs, installs the PHY pipe-clock callback on the HDMI CRTC, and creates the HDMI connector. Hotplug IRQs schedule delayed work to call `drm_helper_hpd_irq_event()`. Encoder enable locks the context, powers and configures the PHY, writes HDMI/video/audio registers, and starts timing generation. Disable invalidates CEC state and relies on the pipe-clock sequence to power down after VP/mixer ordering is honored.

## Dependencies
The driver depends on DRM connector/encoder/EDID/bridge helpers, CEC notifier support, HDMI infoframe helpers, HDMI codec framework, I2C DDC and optional I2C PHY access, GPIO descriptors, regulators, clocks, regmap syscon, runtime PM, device-tree graph parsing, and register definitions from `regs-hdmi.h`.

## Integration Points
It is exported as `hdmi_driver` and binds into the Exynos componentized DRM device. It cooperates with the mixer CRTC through `exynos_drm_crtc_get_by_type()` and `crtc->pipe_clk`, so HDMI PHY power sequencing can be synchronized with TV subsystem shutdown. External bridge support is discovered from OF graph endpoint 1. Audio appears as an `hdmi-codec` platform device.

## Risks
The file carries many hardware-specific mode tables and timing formulas; unsupported pixel clocks are rejected by exact PHY table lookup. Power sequencing is sensitive: regulators, PMU bits, sysreg reference clock, clock parent changes, and PHY reset/write order must remain correct per SoC. Error unwinding spans DDC references, PHY mappings, audio device registration, runtime PM, optional regulators, and bridge references. DVI mode suppresses infoframes and audio, so EDID interpretation directly changes register programming.

## Test and Build Signals
Build with Exynos HDMI compatibles and HDMI codec support. Runtime validation should cover HPD debounce, EDID/DDC fallback, CEC physical-address updates, exact mode acceptance/rejection, HDMI 1.3 and 1.4 timing programming, Exynos5433 APB PHY access, I2C PHY access, audio I2S parameter changes, suspend/resume clock gates, and mixer/HDMI disable ordering.

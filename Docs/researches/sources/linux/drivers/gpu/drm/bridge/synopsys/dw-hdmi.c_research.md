# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c

## Purpose

`dw-hdmi.c` is the reusable DRM bridge core for Synopsys DesignWare HDMI transmitters. It owns HDMI register access, DDC/I2C access when no external DDC adapter is supplied, EDID and HPD handling, video format negotiation, AVI/vendor/HDR infoframes, audio clock/regenerator programming, PHY detection and control, CEC child-device registration, and the exported probe/bind API used by SoC glue drivers.

## Important APIs/data structures

- `struct dw_hdmi` is the private device state. It embeds `struct drm_bridge` and `struct drm_connector`, stores register access (`regm`, `regs`, `reg_shift`), DDC state, PHY callbacks/data, audio state, CEC notifier state, current connector/power state, and negotiated `struct hdmi_data_info`.
- `struct hdmi_data_info` tracks input/output bus formats and encodings, pixel repetition, HDCP enable, limited RGB range, and a nested `struct hdmi_vmode` with pixel/TMDS clock data.
- `struct dw_hdmi_i2c` backs the internal DDC adapter, including serialized transfer state, interrupt completion, segment/register-address tracking, and cached interrupt status.
- `struct dw_hdmi_phy_data` describes internally known PHY types, generation, optional SVSRET support, and optional configure callback.
- Exported integration APIs include `dw_hdmi_probe()`, `dw_hdmi_remove()`, `dw_hdmi_bind()`, `dw_hdmi_unbind()`, `dw_hdmi_resume()`, `dw_hdmi_to_plat_data()`, audio setters such as `dw_hdmi_set_sample_rate()` and `dw_hdmi_audio_enable()`, PHY helpers such as `dw_hdmi_phy_i2c_write()`, `dw_hdmi_phy_read_hpd()`, `dw_hdmi_setup_rx_sense()`, and `dw_hdmi_bus_fmt_is_420()`.
- `dw_hdmi_bridge_funcs` implements the DRM bridge surface: attach/detach, atomic state helpers, bus-format negotiation, atomic check/enable/disable, mode set/valid, detect, and EDID read.

## Control flow

`dw_hdmi_probe()` is the main construction path. It allocates a DRM bridge object, records platform data, parses the graph output bridge if requested, acquires either platform-supplied regmap or MMIO resource, enables `isfr`, `iahb`, and optional `cec` clocks, validates product IDs, detects the PHY, initializes interrupts and DDC/I2C handling, registers optional audio and CEC child platform devices, configures bridge metadata, and calls `drm_bridge_add()`.

Mode negotiation flows through the DRM bridge callbacks. `atomic_get_output_bus_fmts()` ranks sink-supported HDMI formats, deep-color modes, and YCbCr 4:2:0 constraints; `atomic_get_input_bus_fmts()` maps the selected output bus format to acceptable upstream formats. `atomic_check()` stores the chosen input/output formats in `hdmi->hdmi_data`. `mode_set()` caches the adjusted mode for later power-on.

Enable and disable are driven by bridge atomic hooks. `atomic_enable()` records the active connector, clears `disabled`, updates power and PHY interrupt masks, and notifies the HDMI codec plug state. `atomic_disable()` marks the bridge disabled, clears the current connector, updates power and masks, and reports unplugged audio state. Actual mode programming is concentrated in `dw_hdmi_setup()`, which composes video timings, infoframes, color-space conversion, packetizer settings, SCDC/high-TMDS behavior, and PHY state.

Interrupt handling is split into a hard IRQ and threaded IRQ. The hard IRQ services internal I2C completion and wakes the thread for PHY events. The threaded handler flips HPD/RX-sense interrupt polarity, updates software RX-sense state, invalidates CEC physical address on disconnect, and emits DRM HPD notifications.

## Dependencies

This file depends on Linux clocks, IRQs, I2C, regmap, pinctrl, DMA masks, mutexes/spinlocks, OF graph parsing, CEC notifier support, media bus formats, HDMI helpers, SCDC helpers, and DRM atomic bridge/connector/EDID helpers. It includes its local register definitions from `dw-hdmi.h` and child-device data contracts from `dw-hdmi-audio.h` and `dw-hdmi-cec.h`.

Platform glue must provide `struct dw_hdmi_plat_data` with SoC-specific callbacks and policy: mode validation/fixups, PHY ops or PHY configuration, optional supplied regmap/base behavior, output graph port, YCbCr 4:2:0 allowance, DRM infoframe usage, and audio/CEC disabling policy.

## Integration points

The file is a bridge core rather than a standalone platform driver. SoC-specific drivers call `dw_hdmi_probe()` or `dw_hdmi_bind()` and pass platform data. The bridge can either create its own connector or attach to a downstream bridge when `DRM_BRIDGE_ATTACH_NO_CONNECTOR` is used. EDID comes from an external `ddc-i2c-bus` phandle when present, otherwise the core registers its internal HDMI I2C adapter.

Audio integration is by child platform devices named for supported hardware blocks (`dw-hdmi-ahb-audio`, `dw-hdmi-i2s-audio`, or `dw-hdmi-gp-audio`). CEC integration is similarly created through a `dw-hdmi-cec` child when hardware capability and platform policy allow it. HPD state is reported both to DRM and to the HDMI codec plugged callback.

## Risks

- Register programming is highly order-sensitive: power, PHY reset, SCDC, TMDS clock ratio, packetizer, CSC, and infoframe setup all interact.
- DDC has two paths, external adapter and internal controller; the internal path includes interrupt completion and optional pinctrl unwedge handling, which can fail in ways that look like EDID problems.
- Bus-format negotiation has many fallback and deep-color branches. Incorrect format choice can produce color corruption, invalid TMDS rates, or sink incompatibility.
- `dw_hdmi_remove()` unregisters optional child devices and I2C/DDC resources; mismatched construction paths can lead to missing unregisters or double release if platform data ownership is unclear.
- HPD/RX-sense logic intentionally treats RX-sense as a power signal as well as detection input. PHY-specific quirks are embedded in this policy.

## Test/build signals

The file exports GPL symbols and declares `MODULE_ALIAS("platform:dw-hdmi")`, but it relies on glue drivers for instantiation. Useful build signals are successful compilation with DRM bridge, HDMI, CEC, I2C, and audio child-driver options enabled. Runtime signals include product ID detection logs, PHY name detection, EDID read success, HPD IRQ events, bridge attach success, and successful registration of any detected audio/CEC child devices.

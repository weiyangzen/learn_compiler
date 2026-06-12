# Research: sources/linux/drivers/gpu/drm/bridge/inno-hdmi.c

## Purpose

This file provides a reusable INNOSILICON HDMI transmitter bridge library. It initializes the HDMI controller and PHY, exposes DRM bridge operations for HDMI detection, EDID, infoframes, mode validation, and atomic enable/disable, and implements the controller's limited DDC engine as an I2C adapter.

## Important APIs/Data Structures

- `struct inno_hdmi` stores the device, DRM bridge, clocks, MMIO base, optional GRF regmap, DDC adapter state, and platform data.
- `struct inno_hdmi_i2c` stores the synthetic I2C adapter, EDID word/segment addresses, a transfer mutex, and an EDID-ready completion.
- `inno_hdmi_bind()` is the exported entry point for SoC display drivers; it maps registers, enables clocks, initializes hardware, requests IRQs, creates the DDC adapter, registers the bridge, and attaches it to an encoder.
- `struct inno_hdmi_plat_data` and platform PHY configuration tables are consumed to select transmitter settings by pixel/TMDS clock.
- `inno_hdmi_bridge_funcs` supplies HDMI bridge operations including detect, EDID read, HDMI/AVI infoframe hooks, mode validation, and atomic enable/disable.

## Control Flow

- `inno_hdmi_init_hw()` releases digital and analog resets, selects clocking and power defaults, enters standby, initializes DDC timing from the reference or pixel clock, and unmasks hotplug interrupts.
- Mode validation rejects double-clock modes, TMDS rates below 25 MHz, modes above the platform PHY table, and reference-clock rates that cannot round within +/-0.5 percent.
- Atomic enable runs `inno_hdmi_setup()`: it fetches connector and CRTC state, mutes output, selects HDMI or DVI mode based on display info, writes external video timing, configures RGB/YUV/range CSC, updates HDMI infoframes through DRM helpers, reinitializes DDC timing to the TMDS character rate, unmutes output, and powers up the PHY.
- Atomic disable puts the transmitter back into standby and powers down PHY drive blocks.
- DDC transfers write EDID word/segment registers, wait for the EDID-ready interrupt completion, read bytes from the EDID FIFO, and mask the EDID interrupt after each transfer.
- The hard IRQ handles EDID completion and hotplug status; the threaded IRQ reports HPD changes to DRM with `drm_helper_hpd_irq_event()`.

## Dependencies

- Uses DRM bridge, HDMI state/infoframe helpers, EDID helpers, probe helpers, and simple KMS helper headers.
- Uses Linux platform devices, IRQs, MMIO, clocks, I2C adapter APIs, completions, mutexes, regmap/syscon, and HDMI constants.
- Requires platform-specific PHY tables and optional platform callbacks supplied by the caller of `inno_hdmi_bind()`.

## Integration Points

- SoC-specific drivers call `inno_hdmi_bind()` with a DRM encoder and platform data instead of registering this file as its own platform driver.
- The bridge exposes `DRM_BRIDGE_OP_DETECT`, `DRM_BRIDGE_OP_EDID`, `DRM_BRIDGE_OP_HDMI`, and `DRM_BRIDGE_OP_HPD`, with connector type HDMI-A.
- The bridge's DDC adapter is assigned to `bridge.ddc` and used by `drm_edid_read_ddc()`.
- Platform callbacks may program SoC-side HDMI timing or muxing before the bridge writes controller timing registers.

## Risks

- The DDC engine only supports EDID-style reads; unsupported I2C write patterns return `-EINVAL`.
- HDMI Vendor Specific InfoFrame hooks only warn once and do not actually program VSI packets.
- PHY configuration falls back to a default table entry after logging if no table match is found during power-up, even though mode validation should normally reject that mode.
- CSC behavior is limited to RGB input and selected RGB/YUV444 output cases; unsupported output formats can leave default CSC settings.
- Correct DDC timing depends on using the right reference or TMDS clock rate.

## Test/Build Signals

- Build signal is the exported symbol `inno_hdmi_bind` resolving against `drm/bridge/inno_hdmi.h` platform data definitions.
- Runtime bring-up signals include I2C adapter registration, HPD detection through `HDMI_STATUS`, EDID reads via the custom DDC adapter, and successful IRQ handling.
- Mode tests should cover low-clock rejection, PHY-table high-clock rejection, reference-clock tolerance, HDMI vs DVI sink behavior, limited/full RGB range, and YUV444 output.
- Disable/enable cycling should show standby state on disable and correct PHY power-up plus unmuted video/audio on enable.

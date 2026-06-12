# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi4.c

## Purpose

`hdmi4.c` implements the OMAP4 HDMI platform driver and DRM bridge/output glue. It manages HDMI runtime PM, regulator and core power reference counting, IRQ handling for HPD/core/CEC events, full display power sequencing, EDID reads, bridge callbacks, audio platform-device callbacks, component bind/unbind, output registration, OF lane parsing, and platform probe/remove.

## Important APIs/Data Structures

- `struct omap_hdmi` from `hdmi.h` is the main state container.
- `hdmi4_bridge_funcs` exposes attach, mode set, atomic enable/disable, HPD notify, EDID read, and atomic state helpers.
- `hdmi_audio_ops` implements the `omap-hdmi-audio` callback contract: startup, shutdown, start, stop, and config.
- `hdmi4_component_ops` binds HDMI to the parent DSS component master.
- Public core power wrappers `hdmi4_core_enable()` and `hdmi4_core_disable()` are used by CEC and EDID paths to keep the HDMI core powered independently of full video output.

## Control Flow

- `hdmi4_probe()` allocates `struct omap_hdmi` with embedded DRM bridge storage, parses lanes, initializes wrapper/PHY/core blocks, requests the HDMI IRQ, gets the VDDA regulator, enables runtime PM, initializes the omapdss output/bridge, and registers as a component.
- `hdmi4_bind()` receives `struct dss_device`, runtime-powers the block, initializes the HDMI PLL, registers CEC, registers the HDMI audio platform device, creates debugfs, and runtime-powers down.
- `hdmi_power_on_core()` reference-counts core power, enables VDDA, runtime PM, disables HDMI core powerdown, and selects HDMI as the DSS digit clock source.
- `hdmi_power_on_full()` configures PLL for 10x pixel clock, enables/configures PLL and PHY, powers PHY to LDO, calls `hdmi4_configure()`, enables the DSS manager, starts wrapper video, and enables link connect/disconnect IRQs.
- `hdmi4_bridge_enable()` derives HDMI vs DVI mode and AVI infoframe from the connector/CRTC state, powers on full output, restores audio configuration if present, and restarts audio stream if audio was already playing.
- `hdmi4_bridge_edid_read()` temporarily powers the core when needed, initializes DDC, reads EDID through `drm_edid_read_custom()`, derives CEC physical address from EDID, updates CEC, and drops temporary power.
- Audio callbacks synchronize ALSA-style start/config/shutdown with display state and the HDMI core audio helper functions.

## Dependencies

- Linux platform, runtime PM, regulator, IRQ, mutex/spinlock, component, OF graph, and clock-related APIs.
- DRM bridge, atomic state helper, and EDID APIs.
- OMAP DSS internals for output registration, manager enable/disable, TV pixel clock setting, debugfs, and HDMI/VENC clock selection.
- HDMI helpers from `hdmi.h`, `hdmi4_core.h`, and `hdmi4_cec.h`.
- OMAP HDMI audio platform interface and Linux CEC framework.

## Integration Points

- Parent DSS component supplies `struct dss_device`; HDMI registers an `omapdss` output named `hdmi.0` on `OMAP_DSS_CHANNEL_DIGIT`.
- The DRM encoder attaches to this bridge, which forwards to `output.next_bridge`.
- HDMI audio is exposed as a child platform device named `omap-hdmi-audio`.
- The IRQ handler calls wrapper helpers for link power changes and calls `hdmi4_cec_irq()` for core CEC interrupts.
- EDID and HPD paths update CEC physical address using `hdmi4_cec_set_phys_addr()`.

## Risks

- Power sequencing is multi-layered: core reference count, runtime PM, regulator, PLL, PHY, wrapper video, DSS manager, audio, and CEC must stay balanced.
- The IRQ handler handles simultaneous connect/disconnect by cycling PHY power; HPD edge behavior is hardware-sensitive.
- EDID read contains a FIXME for moving CEC physical-address handling to a more appropriate connector update path.
- Audio callbacks use both a mutex and spinlock; incorrect ordering or state updates could race display enable/disable.
- `BUG_ON(r)` in EDID runtime get assumes temporary core enable always guarantees runtime PM success.

## Test/Build Signals

- Build coverage requires `CONFIG_OMAP4_DSS_HDMI`.
- Runtime signals include successful probe, component bind, debugfs `hdmi`, bridge attachment, mode set/enable, EDID read, HPD IRQ handling, video start/stop, and audio child device registration.
- Hardware tests should cover HDMI and DVI sinks, connect/disconnect storms, EDID failure, CEC enabled/disabled builds, audio start before/after display enable, and suspend/resume.

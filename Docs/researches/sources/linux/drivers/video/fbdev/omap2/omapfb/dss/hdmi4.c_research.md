# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi4.c

## Purpose
This file implements the OMAP4-generation HDMI DSS output driver. It binds the HDMI wrapper, PLL, PHY, core, DSS output, interrupt handling, EDID access, display enable/disable, HDMI/DVI mode, infoframe storage, and the OMAP HDMI audio child device for HDMI version 4 hardware.

## Important APIs/Data Structures
The file uses a singleton `static struct omap_hdmi hdmi` defined by `hdmi.h`. Its output operation table is `hdmi_ops`, a `struct omapdss_hdmi_ops` with connect/disconnect, enable/disable, timing check/set/get, EDID read, infoframe set, and HDMI mode set callbacks. Audio integration uses `hdmi_audio_ops`, a `struct omap_hdmi_audio_ops` with startup, shutdown, start, stop, and config callbacks.

Key helpers include `hdmi_runtime_get/put()`, `hdmi_irq_handler()`, `hdmi_init_regulator()`, `hdmi_power_on_core()`, `hdmi_power_on_full()`, `hdmi_power_off_full()`, `read_edid()`, `hdmi_start_audio_stream()`, `hdmi_stop_audio_stream()`, `hdmi_probe_of()`, and `hdmi_audio_register()`.

## Control Flow
Component bind stores the platform device in the singleton, initializes locks, parses OF PHY lanes when present, initializes wrapper, PLL, PHY, and core sub-blocks, requests the threaded HDMI IRQ, enables runtime PM, registers the `hdmi.0` omapdss output on the DIGIT channel, registers the `omap-hdmi-audio` child device, and creates the HDMI debugfs dump.

Connect obtains the VDDA regulator, connects the DIGIT overlay manager, and attaches the downstream display. Display enable locks HDMI state, powers on the full HDMI path, restores saved audio configuration if any, and starts audio if it was marked playing. Full power-on enables core power and runtime PM, selects HDMI over VENC in DSS, clears IRQs, computes and enables/configures the HDMI PLL, configures the PHY, powers PHY LDO, configures HDMI core/video wrapper, disables TV gamma, sets manager timings, starts wrapper video, enables the manager, and enables link connect/disconnect IRQs. Disable stops audio, disables IRQs, disables the manager and wrapper video, powers off PHY and PLL, and drops core power.

EDID reads temporarily power on only the HDMI core if full display power is not active. Audio callbacks require HDMI mode and an enabled display, configure core/wrapper audio with the current pixel clock, and use a spinlock to coordinate playback state with display enable/disable.

## Dependencies
The file depends on `hdmi.h`, HDMI4 core helpers from `hdmi4_core.h`, DSS manager/runtime/clock helpers from `dss.h`, feature queries from `dss_features.h`, omapfb DSS public interfaces, the OMAP HDMI audio interface, regulator, clock, OF graph, interrupt, component, and PM runtime APIs.

## Integration Points
The DSS component master binds this driver as `omapdss_hdmi`. It registers `OMAP_DSS_OUTPUT_HDMI`, uses the DIGIT manager, calls DSS to select `DSS_HDMI_M_PCLK`, uses DISPC for TV pixel clock/gamma/manager timing, and registers an audio platform device consumed by the OMAP HDMI audio driver. It delegates low-level wrapper, PLL, PHY, core, EDID, and audio register programming to HDMI helper files declared in `hdmi.h`.

## Risks
The driver uses a singleton, so it assumes one HDMI instance. The power-on path has many ordered resources; error unwinding must keep PLL, PHY, wrapper video, manager, runtime PM, and regulator balanced. HDMI connect/disconnect IRQ handling changes PHY power state directly and must tolerate simultaneous link events. Audio callbacks depend on display-enabled and HDMI-mode state; misordered display/audio calls return `-EPERM` or may abort stored audio config. The source snapshot shows apparent duplicated declarations and an extra brace around `hdmi_power_on_full()`/`hdmi_probe_of()`, which should be caught by compilation.

## Test and Build Signals
Build with HDMI4 core/wrapper/PLL/PHY helpers, omapfb DSS HDMI support, OMAP HDMI audio, component framework, OF, regulators, interrupts, and runtime PM. Runtime tests should verify bind/unbind, OF lane parsing, output registration, connect/disconnect, timing validation and pixel clock propagation, EDID read with core-only power, full display enable/disable, hotplug connect/disconnect IRQ behavior, audio startup/config/start/stop/shutdown, HDMI vs DVI audio gating, and debugfs HDMI register dumps.

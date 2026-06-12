# Research: sources/linux/drivers/gpu/drm/tegra/hdmi.c

## Purpose
`hdmi.c` implements the Tegra HDMI/SOR output driver. It handles platform probing, host1x client registration, DRM connector/encoder setup, TMDS pad programming, mode validation, HDMI/DVI enable and disable, audio setup, ELD/infoframes, debugfs register dumps, runtime PM, and HDA scratch interrupts.

## Important APIs/data structures
Private state is `struct tegra_hdmi`, which embeds a host1x client and `struct tegra_output`, plus regulators, registers, IRQ, clocks, reset, SoC config, audio format, pixel clock, HDMI/DVI flags, debugfs state, and audio mutex. SoC behavior is described by `struct tegra_hdmi_config`; electrical tables use `struct tmds_config`. Important callbacks include DRM connector funcs, encoder helper funcs, HDMI codec ops, host1x client ops, IRQ handler, and platform probe/remove.

## Control flow
Probe allocates state, gets clocks/resets/regulators, probes common output resources, maps registers, requests the IRQ, enables runtime PM/OPP, and registers as a host1x client. Host1x init creates the encoder and connector or bridge connector, initializes output/CEC, enables regulators, and registers an HDMI audio codec for non-HDA SoCs. Encoder enable resumes hardware, locks audio, enables HDA scratch interrupts, sets clocks, programs display-controller timing, configures HDMI packet/audio state, selects TMDS settings, powers SOR, attaches it to the head, enables the DC HDMI bit, and then enables infoframes/audio. Disable reverses packets/audio and suspends the host1x client.

## Dependencies
The file depends on DRM connector/encoder helpers, EDID/ELD and HDMI infoframe helpers, Linux clk/regulator/reset/runtime PM/OPP/debugfs, host1x, `hda.c`, `output.c`, `dc.h`, and register macros from `hdmi.h`.

## Integration points
It plugs into common output probing for DDC, HPD, bridges, panels, and CEC. Audio integrates either via HDA scratch interrupts or a registered `hdmi-codec` platform device. Atomic clock setup uses `tegra_dc_state_setup_clock()`.

## Risks
HDMI enable sequencing is timing-sensitive and SoC-specific. Audio state is protected by disabling the IRQ under `audio_lock`, so lock/IRQ ordering matters. Mode validation only checks rounded parent clock availability. The encoder helper table visibly assigns `.enable` twice, which is harmless in C initialization only if the values match but is a maintainability warning.

## Test/build signals
Signals include connector detection, EDID mode enumeration, successful mode set, working DVI fallback, valid audio N/CTS logs, HDA scratch IRQ reconfiguration, debugfs register reads while active, and no regulator, clock, reset, or host1x registration errors.

# Research: sources/linux/drivers/gpu/drm/sti/sti_hdmi.c

## Purpose
`sti_hdmi.c` implements the HDMI bridge, connector, HPD/IRQ handling, EDID/CEC integration, infoframe programming, audio-codec integration, and mode/clock configuration for STi HDMI output.

## Important APIs/Data Structures
`struct sti_hdmi_connector` wraps the DRM connector, encoder, HDMI pointer, and colorspace property. The runtime `struct sti_hdmi` is declared in `sti_hdmi.h`. Important functions include `hdmi_irq()`, `hdmi_irq_thread()`, `hdmi_config()`, `hdmi_infoframe_write_infopack()`, `hdmi_avi_infoframe_config()`, `hdmi_audio_configure()`, `sti_hdmi_pre_enable()`, `sti_hdmi_disable()`, and `sti_hdmi_bind()`. Audio integration uses `hdmi_codec_ops`.

## Control Flow
Probe allocates a bridge, obtains the DDC adapter, maps HDMI registers, selects PHY ops from OF match data, gets pixel/TMDS/PHY/audio clocks, samples HPD, installs threaded IRQ handling, deasserts reset, adds the bridge, and registers as a component. Bind finds the TMDS encoder from TVOUT, attaches the bridge, creates an HDMI-A connector with DDC, installs the colorspace property, attaches encoder, registers an HDMI audio codec, initializes audio infoframe data, registers CEC notifier, and enables default interrupts. Pre-enable enables clocks, starts the PHY, programs active area, interrupts, HDMI config, AVI/audio/vendor infoframes, and software reset. Disable clears device enable, interrupts, PHY, infoframes, default colors, clocks, and CEC physical address.

## Dependencies
The file depends on DRM bridge/EDID/infoframe/connector helpers, HDMI codec APIs, CEC notifier APIs, Linux I2C/clock/reset/IRQ APIs, local HDMI PHY ops, and VTG coordinate helpers.

## Integration Points
TVOUT supplies the TMDS encoder and path routing. `sti_hdmi_tx3g4c28phy.c` supplies PHY start/stop. ALSA HDMI codec callbacks update audio registers and infoframes. Connector EDID updates feed CEC physical address and ELD audio reads.

## Risks
Several paths return generic `-EINVAL` after partial setup. IRQ status is shared between hard and threaded handlers. Infoframe packing must match slot register layout. Audio configuration only accepts I2S with specific clock-provider/inversion constraints. DDC adapter cleanup must match probe success state.

## Test/Build Signals
Runtime signals include HPD IRQ events, EDID mode enumeration, 50 Hz pixel-clock validation, PHY PLL lock wait completion, infoframe registers in debugfs, HDMI audio codec registration, ELD reads, and CEC physical address updates.

# Research: sources/linux/sound/soc/codecs/lochnagar-sc.c

## Purpose
Implements a compact ASoC platform component for the Cirrus Logic Lochnagar sound-card interface. It exposes line and USB audio DAIs, DAPM endpoints, format checks, runtime hardware constraints, and MCLK handling for Lochnagar boards.

## Important APIs/Data Structures
`struct lochnagar_sc_priv` stores the required `mclk`. `lochnagar_sc_widgets` defines `Line Jack` and `USB Audio` endpoints. `lochnagar_sc_routes` connects line jack and USB audio widgets to DAI playback/capture streams. Constraint lists restrict line channels to 4 or 8 and rates to common 8 kHz through 192 kHz integer/fractional rates. `lochnagar_sc_dai` registers three DAIs: `lochnagar-line`, `lochnagar-usb1`, and `lochnagar-usb2`.

## Control Flow
`lochnagar_sc_probe()` allocates private state, gets `mclk`, stores driver data, and registers the component and DAI array. Generic `lochnagar_sc_startup()` applies the rate constraint list and adds a hardware rule that caps rate based on frame bits and a 24.576 MHz limit. Line startup additionally enables MCLK and adds the 4/8 channel constraint; line shutdown disables MCLK. `set_fmt` callbacks validate that line mode is I2S, normal bit/frame polarity, codec bit/frame consumer, while USB mode is I2S, normal polarity, codec bit/frame provider.

## Dependencies
Depends on platform-driver registration, the common clock framework, ASoC component/DAI/DAPM APIs, ALSA PCM constraint APIs, and Lochnagar MFD headers for board integration. The device tree compatible is `cirrus,lochnagar2-soundcard`.

## Integration Points
Machine or simple-card style links use the DAI names to connect line and USB paths. The `mclk` clock must be provided by the parent Lochnagar device. DAPM exposes physical/logical endpoints `Line Jack` and `USB Audio`, and format validation enforces the expected clock roles between the Lochnagar bridge and its peers.

## Risks
If `lochnagar_sc_line_startup()` enables MCLK and then `lochnagar_sc_startup()` fails, the function returns without disabling MCLK, creating a potential imbalance on startup error. The strict format checks reject any non-I2S, inverted polarity, or alternate clock-role configuration. Rate validation depends on frame bits, so unusual sample widths/channel counts can reduce the allowed maximum rate.

## Test/Build Signals
Build signals include successful platform driver compilation with Lochnagar MFD headers and clock APIs. Runtime signals include successful `mclk` lookup, component registration, accepted DAI formats, ALSA constraint enforcement for rates/channels, balanced MCLK enable/disable on line stream open/close, and DAPM routes between line/USB widgets and streams.

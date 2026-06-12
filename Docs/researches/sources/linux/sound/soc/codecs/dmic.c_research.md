# Research: sources/linux/sound/soc/codecs/dmic.c

## Purpose
`dmic.c` implements a generic registerless Digital Microphone codec component for ASoC. It provides a capture-only DAI named `dmic-hifi`, controls optional enable GPIO and VREF regulator sequencing through DAPM events, and allows platform/device-tree properties to tune startup and mode-switch delays.

## Important APIs/data structures
`struct dmic` holds the optional `dmicen` GPIO descriptor, optional `vref` regulator, wakeup delay, and stop-time mode-switch delay. The main ASoC objects are `dmic_dai`, `dmic_dai_ops`, `dmic_dapm_widgets[]`, `intercon[]`, and `soc_dmic`. Module parameters `wakeup_delay` and `modeswitch_delay` override device properties.

## Control flow
Platform probe optionally reads `num-channels` from OF, validates it in the 1 to 8 range, clones the default DAI descriptor if a channel limit override is needed, and registers the component. Component probe allocates `struct dmic`, obtains optional `vref` and `dmicen`, reads `wakeup-delay-ms` and `modeswitch-delay-ms`, applies module parameter overrides, caps mode-switch delay at 70 ms, and stores driver data. During DAPM `POST_PMU`, the AIF widget asserts the enable GPIO, enables `vref`, and sleeps for wakeup delay. During `POST_PMD`, it deasserts GPIO and disables `vref`. The trigger callback delays on `SNDRV_PCM_TRIGGER_STOP` when mode-switch delay is configured.

## Dependencies
The driver depends on platform-device binding, OF properties, GPIO consumer API, regulator consumer API, ASoC DAPM, and PCM format/rate definitions. It has no hardware register map.

## Integration points
The platform alias is `platform:dmic-codec`, and OF compatible is `dmic-codec`. Optional bindings include `num-channels`, `wakeup-delay-ms`, `modeswitch-delay-ms`, `dmicen` GPIO, and `vref` regulator. The DAPM route is `DMic -> DMIC AIF -> Capture`.

## Risks
The default DAI advertises continuous sample rates and broad PCM/DSD formats because the actual DMIC controller often enforces the real limits. Incorrect `num-channels` rejects probe. Delay module parameters globally override per-device properties. Regulator enable failure aborts DAPM power-up after GPIO may already have been asserted, relying on the next power-down path or error handling to settle hardware state.

## Test/build signals
Build should cover a platform driver with GPIO and regulator stubs enabled. Runtime validation should check component registration, optional channel override, `vref` enable/disable balancing, GPIO transitions around capture start/stop, and that mode-switch delay never exceeds `MAX_MODESWITCH_DELAY`.

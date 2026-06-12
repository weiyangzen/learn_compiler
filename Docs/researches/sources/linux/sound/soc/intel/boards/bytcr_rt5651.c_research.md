# Research: sources/linux/sound/soc/intel/boards/bytcr_rt5651.c

## Purpose
This Baytrail/Baytrail-CR RT5651 machine driver provides quirk-driven routing for RT5651 boards. It supports DMIC/analog mic maps, jack-detect source and over-current parameters, optional MCLK, SSP0/SSP2 and AIF1/AIF2 selection, external amplifier GPIO, headphone-detect GPIO, and user-visible component metadata.

## Important APIs/Data Structures
- `struct byt_rt5651_private` stores MCLK, external amp GPIO, optional headphone detect GPIO, jack state, and codec device reference.
- Quirk bits encode mic input map, Realtek jack-detect properties, DMIC enable, MCLK enable/frequency, SSP/AIF routing, headphone L/R swap, mono speaker, and jack polarity.
- `byt_rt5651_quirk_table` maps DMI identities to quirks and optional GPIO mappings.
- `byt_rt5651_dais` contains media/deep-buffer FEs and a mutable `SSP2-Codec` BE.

## Control Flow
Probe allocates private data, rewrites codec component name from ACPI, gets the physical codec device, detects Baytrail-CR and optionally reads ACPI `CHAN`, applies DMI and module quirks, adds codec software-node properties before registration, installs GPIO mappings, resolves ext-amp and headphone-detect GPIOs, logs quirks, mutates codec DAI and CPU DAI for AIF2/SSP0, gets optional MCLK, builds component/long-name strings, fixes platform names, applies SOF naming/PM ops, and registers the card. BE init adds selected mic and SSP routes, adds controls, resets MCLK rate, creates a headset jack when a Realtek jack source or GPIO detect is available, and attaches jack detection to the codec.

## Dependencies
The file depends on ACPI, DMI, GPIO/fwnode APIs, clocks, input keys, RT5651 codec APIs, SST Atom controls, and Intel SoC quirk helpers.

## Integration Points
It integrates with codec software-node properties such as `realtek,jack-detect-source`, `realtek,over-current-*`, `realtek,dmic-en`, and `realtek,jack-detect-not-inverted`. It uses `card.components` to pass speaker, mic, and headphone swap metadata to userspace.

## Risks
Static global quirk and DAI-link mutation assume a single card instance. Missing MCLK causes fallback to BCLK PLL input by clearing `BYT_RT5651_MCLK_EN`. External amplifier GPIO failures can defer or fail probe. The local source shows likely syntax/build anomalies: a duplicated `snd_soc_dai_set_sysclk(` assignment, a duplicated DMI `.driver_data` line, and a duplicated `snd_soc_dapm_add_routes(` assignment in init.

## Test/Build Signals
Compile should catch the duplicated statement anomalies and validate RT5651 symbols. Runtime validation should inspect quirk logs, software-node property installation/removal, ext-amp DAPM events, SSP0 S16_LE versus SSP2 S24_LE fixup, MCLK fallback, jack button handling, and suspend/resume jack reattachment.

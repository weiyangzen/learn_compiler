# Research: sources/linux/sound/soc/ti/j721e-evm.c

## Purpose
This is the ASoC machine driver for TI J721E/J7200 common processor board audio, with optional IVI expansion. It builds an ALSA card around McASP CPU DAIs and one or more PCM3168A codecs, adds DAPM widgets/routes for CPB and IVI connectors, and manages board-specific clocking for 48 kHz and 44.1 kHz families.

## Important APIs/Data Structures
Key state is held in `struct j721e_priv`, which owns the `snd_soc_card`, dynamic DAI links, codec configuration prefixes, calculated rate interval, PLL/HSDIV rates, per-domain state, and a mutex. `struct j721e_audio_domain` tracks codec and McASP clocks, active stream count, active rate, and selected parent. `j721e_audio_ops` provides startup, hw_params, and shutdown callbacks. OF match data selects CPB-only versus CPB+IVI link counts and fallback PLL rates.

## Control Flow
`j721e_soc_probe()` validates the DT node, allocates card/link state, parses the card name, builds CPB links, conditionally builds IVI links, calculates the allowed sample-rate range, then registers the card. Runtime startup constrains stream rates to an already active domain rate or to the board-computed interval, then resets TDM slots to stereo 32-bit. `hw_params` narrows slot width for 16-bit samples, configures reference clocks, sets codec and McASP sysclk, and records the active rate. Shutdown decrements domain use and clears rate state when the last stream closes.

## Dependencies
The file uses ASoC core card/link/DAPM APIs, common clock APIs, OF parsing, and McASP clock IDs from `davinci-mcasp.h`. It relies on DT phandles for `ti,cpb-mcasp`, `ti,cpb-codec`, and IVI equivalents, plus named clocks such as `cpb-codec-scki-48000` and `ivi-mcasp-auxclk-44100`.

## Integration Points
The driver integrates with McASP platform DAIs through phandle-based CPU/platform components and with PCM3168A codec DAIs named `pcm3168a-dac` and `pcm3168a-adc`. Codec prefixes such as `codec-1`, `codec-a`, and `codec-b` are used by DAPM route names. It also provides board compatibility strings `ti,j721e-cpb-audio`, `ti,j721e-cpb-ivi-audio`, and `ti,j7200-cpb-audio`.

## Risks
Clock selection is shared across domains through `hsdiv_rates`, so invalid or missing parent clocks can reject otherwise valid rates. IVI probing treats a missing codec-b as a warning and returns success without adding IVI links, which could hide partial DT mistakes. Active-rate locking means simultaneous streams must share a rate. The typo-like local name `compnent` is harmless but makes maintenance easier to misread.

## Test/Build Signals
Build coverage comes from the platform driver and OF match table compiling with ASoC and clock APIs. Runtime signals include `dev_err_probe()` failures for card registration and clock acquisition, `No valid clock configuration` messages for unsupported rates, and successful card registration with the expected number of DAI links/config prefixes.

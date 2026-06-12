# Research: sources/linux/sound/soc/intel/boards/bdw-rt5677.c

## Purpose
This Broadwell machine driver supports RT5677 codec systems, including speaker/headphone routing, headset detection GPIOs, an SSP0 codec back end, and a non-DPCM SPI wake-on-voice DSP buffer link.

## Important APIs/Data Structures
- `struct bdw_rt5677_priv` stores headphone-enable GPIO and codec component state.
- ACPI GPIO mappings name `plug-det-gpios`, `mic-present-gpios`, and `headphone-enable-gpios`.
- `bdw_rt5677_dais` defines `System PCM`, `Codec DSP` capture-only wake-on-voice, and `Codec` SSP0 back end.
- Suspend/resume hooks disable and force-enable codec `MICBIAS1`.

## Control Flow
`bdw_rt5677_probe()` allocates private data, fixes platform component names, applies SOF-specific card naming, and registers the card. `bdw_rt5677_init()` installs ACPI GPIO mappings, selects codec ASRC clocks, obtains the headphone amplifier GPIO, creates headphone/mic jacks backed by GPIO detection, stores the component, and forces `MICBIAS1`. BE `hw_params` configures sysclk from MCLK, while the DSP link configures PLL1 for wake-on-voice.

## Dependencies
The driver depends on ASoC core, ACPI, GPIO consumers, jack APIs, RT5677 codec definitions, SPI platform components for the DSP buffer, and `haswell-pcm-audio`.

## Integration Points
The codec BE links `i2c-RT5677CE:00` / `rt5677-aif1`, while the DSP link uses CPU/platform `spi-RT5677AA:00` and codec DAI `rt5677-dspbuffer`. The platform driver name and alias are `bdw-rt5677`.

## Risks
The driver relies on ACPI GPIO ordering matching the enum indexes. Headphone amplifier GPIO lifetime is manual: `gpiod_get()` in init and `gpiod_put()` in exit. The local source shows a duplicated `rt5677_sel_asrc_clk_src(component, RT5677_DA_STEREO_FILTER |` line in `bdw_rt5677_init()`, which is a likely syntax/build break unless this repository intentionally preserves malformed source for study.

## Test/Build Signals
Compile should validate RT5677 codec APIs, SPI component availability, and the apparent duplicated function-call line. Runtime success is visible through card registration, wake-on-voice DAI registration, GPIO-backed jack reports, headphone amp power sequencing, and suspend/resume MICBIAS handling.

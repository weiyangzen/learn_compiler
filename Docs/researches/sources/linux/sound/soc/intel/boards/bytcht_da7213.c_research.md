# Research: sources/linux/sound/soc/intel/boards/bytcht_da7213.c

## Purpose
This Baytrail/Cherrytrail machine driver supports Dialog DA7212/DA7213 codecs on SSP2. It describes headphone, headset mic, onboard mic, and aux-in routing and configures the codec clock/PLL for audio streams.

## Important APIs/Data Structures
- `controls`, `dapm_widgets`, and `audio_map` define the exposed pins and routes.
- `dailink` provides two Merrifield/SST FE links and one SSP2 codec BE link.
- `aif1_ops` constrains FE startup to 48 kHz; `ssp2_ops` starts/stops DA7213 PLL around BE stream use.
- `codec_name` is filled from ACPI to update the DAI link codec component.

## Control Flow
`bytcht_da7213_probe()` sets card device data, finds the default `i2c-DLGS7213:00` DAI entry, resolves the actual ACPI codec device, fixes DAI platform names, applies SOF or legacy card naming, optionally enables PM ops, registers the card, and stores driver data. The BE fixup forces 48 kHz stereo 24-bit I2S on CPU SSP2. BE `hw_params` selects MCLK and starts the DA7213 SRM PLL; `hw_free` stops it.

## Dependencies
The file depends on ASoC core, ACPI, DA7213 codec definitions, and SST Atom controls. Kconfig selects `SND_SOC_DA7213`.

## Integration Points
The platform driver name and alias are `bytcht_da7213`. The card integrates with either `sst-mfld-platform` or a platform name supplied by ACPI match data.

## Risks
PLL setup failure returns `-EIO`, masking the exact codec return code for start/stop failures. The driver assumes Mic1 is headset and Mic2 is onboard mic; boards with different wiring need a separate quirk or driver adjustment.

## Test/Build Signals
Build should resolve DA7213 clock constants and SST DPCM indexes. Runtime testing should verify 48 kHz-only FE behavior, correct SSP2 I2S formatting, PLL start/stop logs, and playback/capture through the routed jacks and mics.

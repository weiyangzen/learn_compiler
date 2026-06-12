# Research: sources/linux/sound/soc/intel/boards/bytcht_cx2072x.c

## Purpose
This Baytrail/Cherrytrail DPCM machine driver supports Conexant CX2072X codecs over SSP2. It defines headphone, headset mic, internal mic, speaker routes, 48 kHz FE constraints, and codec jack integration.

## Important APIs/Data Structures
- DAPM widgets/routes expose `Headphone`, `Headset Mic`, `Int Mic`, and `Ext Spk`.
- `byt_cht_cx2072x_headset` and pin mappings handle headset jack reporting.
- `byt_cht_cx2072x_dais` has media/deep-buffer FEs indexed by `MERR_DPCM_AUDIO` and `MERR_DPCM_DEEP_BUFFER`, plus `SSP2-Codec` BE.
- A static `codec_name` buffer is used to rewrite the codec component name from ACPI.

## Control Flow
The probe finds the codec DAI entry, resolves the ACPI device matching `mach->id`, rewrites the codec component name, fixes platform names, applies SOF or legacy card naming, optionally installs PM ops, and registers the card. BE init adds ACPI GPIO mappings, sets idle bias, configures CX2072X external PLL sysclk to 19.2 MHz, creates the headset jack, sets codec jack detection, and sets a BCLK ratio of 50. The BE fixup forces 48 kHz stereo S24_LE and configures CPU SSP2 as two-slot 24-bit I2S.

## Dependencies
The file depends on ASoC DPCM, ACPI, GPIO, CX2072X codec APIs, SST Atom controls, and platform component `sst-mfld-platform`.

## Integration Points
It integrates with ACPI machine match data through `mach->id` and `mach->mach_params.platform`. It uses `snd_soc_acpi_sof_parent()` to reuse the driver on SOF-backed Baytrail/Cherrytrail systems while preserving topology-facing names.

## Risks
If ACPI lookup fails, probe returns `-ENOENT`. If the codec DAI entry is not found, `dai_index` remains zero and later name rewriting could target the wrong DAI. The GPIO mapping is best-effort and only warns, so boards with broken GPIO tables may register without working jack detection.

## Test/Build Signals
Build requires `SND_SOC_CX2072X` and SST Atom controls. Runtime signals include a registered `bytcht-cx2072x` or SOF-named card, 48 kHz FE constraints, successful `snd_soc_dai_set_fmt()`/`set_tdm_slot()`, and headset jack reporting.

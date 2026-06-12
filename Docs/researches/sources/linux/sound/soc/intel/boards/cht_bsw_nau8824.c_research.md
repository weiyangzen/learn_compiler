# Research: sources/linux/sound/soc/intel/boards/cht_bsw_nau8824.c

## Purpose
This Cherrytrail/Braswell machine driver supports the Nuvoton NAU88L24/NAU8824 codec on SSP2. It defines speaker, headphone, headset mic, internal mic routes and configures FLL/sysclk and multi-button headset detection.

## Important APIs/Data Structures
- `struct cht_mc_private` stores the headset jack.
- `cht_dailink` has two SST FEs and one `SSP2-Codec` BE using `i2c-10508824:00` and `NAU8824_CODEC_DAI`.
- `cht_codec_init()` creates a headset jack with four buttons and calls `nau8824_enable_jack_detect()`.
- `snd_soc_card_cht` is the card registered by probe.

## Control Flow
Probe allocates private data, fixes platform names from ACPI machine data, applies SOF or legacy card naming, sets `components` from `nau8824_components()`, optionally installs PM ops, and registers the card. BE startup constrains rate to 48 kHz. BE fixup forces 48 kHz stereo S24_LE and configures codec TDM slots. BE `hw_params` programs NAU8824 FLL from the stream rate.

## Dependencies
The driver depends on ASoC core, NAU8824 codec APIs, input key codes, SST Atom controls, and ACPI machine data.

## Integration Points
The platform driver name and alias are `cht-bsw-nau8824`. It integrates with userspace through `nau8824_components()` metadata and with SOF by changing card/driver names and PM ops when a SOF parent is detected.

## Risks
The BE fixup calls `snd_soc_dai_set_tdm_slot()` on the codec DAI with a transmit mask of `0xf` and receive mask of `0x1`; topology and codec driver expectations must match this asymmetric mask. Jack detection depends on codec support for four buttons.

## Test/Build Signals
Build should resolve NAU8824 symbols and SST indexes. Runtime validation should check FLL programming, 48 kHz-only streams, TDM slot setup, components string, and headset button key mapping.

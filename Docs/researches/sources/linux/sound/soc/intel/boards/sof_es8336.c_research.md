# Research: sources/linux/sound/soc/intel/boards/sof_es8336.c

## Purpose
This file implements the Intel SOF machine driver for Everest ES8316/ES8336/ES8326-style codecs. It manually constructs SSP codec, DMIC, HDMI playback, and optional HDMI capture links while handling board-specific GPIO and jack-detection quirks.

## Important APIs and Data Structures
`struct sof_es8336_private` stores codec device reference, speaker/headphone GPIOs, jack, HDMI PCM list, speaker state, and delayed work. Quirk macros encode codec SSP, DMIC, speaker GPIO index, headphone GPIO, jack inversion, headset mic port, and HDMI capture SSP ports. `sof_card_dai_links_create()` builds the DAI-link array.

## Control Flow
Probe combines platform ID quirks, DMI quirks, NHLT SSP data, DMIC count, and optional module override. It computes link count, creates links, resolves codec ACPI name and DAI name, attaches optional software properties for inverted jack detect, installs ACPI GPIO mappings, acquires GPIOs, initializes delayed pop-suppression work, sets card components, and registers the card. Late probe builds HDMI controls from the first collected HDMI PCM.

## Dependencies
The driver depends on ASoC, ACPI GPIO mapping, DMI, GPIO descriptor APIs, HDA DSP HDMI helpers, ES8316/ES8336 codec naming conventions, and platform topology quirk data.

## Integration Points
It integrates with `snd_soc_acpi_mach` for platform, codec HID, topology quirk mask, I2S link mask, and DMIC count. DMI entries add otherwise-undetectable GPIO and mic routing quirks. HDMI playback uses HDA `ehdaudio0D2`; HDMI capture uses dummy codecs on selected SSP pins.

## Risks
The quirk bit layout is dense and some fields overlap conceptually with topology settings; wrong overrides can make links incompatible with the loaded topology. GPIO ownership and delayed work must be cleaned up correctly. The driver returns `-ENOENT` if no HDMI PCM is found in late probe despite default HDMI link creation.

## Test and Build Signals
Build requires HDA DSP common helper support. Runtime signals include logged quirk mask, correct codec name fixup for `ESSX8336` or `ESSX8326`, successful GPIO acquisition or warnings, headset jack creation, speaker pop GPIO toggling, DMIC/HDMI link registration, and HDMI controls in late probe.

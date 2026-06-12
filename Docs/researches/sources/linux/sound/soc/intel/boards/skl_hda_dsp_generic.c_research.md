# Research: sources/linux/sound/soc/intel/boards/skl_hda_dsp_generic.c

## Purpose
This is a generic HDA DSP machine driver for SKL/KBL/BXT/APL style platforms with optional HDA external codec, iDisp HDMI, DMIC, and Bluetooth offload links. It delegates most DAI-link construction to `sof_board_helpers`.

## Important APIs and Data Structures
The driver uses `struct sof_card_private`, `SOF_LINK_ORDER`, and `SOF_LINK_IDS` to construct a fixed topology-compatible link sequence. `skl_hda_get_board_quirk()` converts the ACPI Bluetooth link mask into common board quirks. `skl_set_hda_codec_autosuspend_delay()` uses `hdac_hda_priv` and `snd_hda_set_power_save()`.

## Control Flow
Probe allocates a card, creates a board context, detects HDA codec and iDisp presence from `mach_params.codec_mask`, sets custom link order/IDs, asks `sof_intel_board_set_dai_link()` to build links, adds DMIC component metadata, fixes platform names, registers the card, and sets HDA codec autosuspend delay after success.

## Dependencies
Dependencies include ASoC, HDA codec bridge headers, SOF HDA platform definitions, ACPI machine data, and `sof_board_helpers`. It imports `SND_SOC_INTEL_SOF_BOARD_HELPERS`.

## Integration Points
The card late probe calls `sof_intel_board_card_late_probe()` for HDMI controls. `add_dai_link` ignores HDMI FE links when no iDisp codec is present. HDA external codec links are created by the helper as analog and digital BE links.

## Risks
The BE IDs must remain aligned with topology constants. `strstr()` checks on codec and stream names can misclassify links if naming conventions change. Autosuspend configuration only touches the first matching HDA codec bus.

## Test and Build Signals
Build should resolve the SOF board helper namespace. Runtime validation should show `hda-dsp` card registration, optional DMIC `cfg-dmics` component string, ignored HDMI FE links without iDisp, HDMI controls with iDisp, and a 1000 ms HDA autosuspend delay.

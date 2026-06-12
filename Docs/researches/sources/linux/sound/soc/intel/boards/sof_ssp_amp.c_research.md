# Research: sources/linux/sound/soc/intel/boards/sof_ssp_amp.c

## Purpose
This SOF machine driver supports Intel platforms with an SSP-connected speaker amplifier, currently RT1308 or CS35L41, with optional HDMI playback, HDMI capture, DMIC, and BT offload links.

## Important APIs and Data Structures
It uses common board quirks plus a driver-specific `SOF_HDMI_PLAYBACK_PRESENT` bit. Custom link order and BE IDs preserve topology compatibility for HDMI-in capable topologies. `sof_card_dai_links_create()` delegates link creation to `sof_intel_board_set_dai_link()` and then fills amp-specific fields through Cirrus or Realtek helpers.

## Control Flow
Probe applies board ID driver data, creates the common context, adjusts DMIC behavior for non-Chromebook no-DMIC systems, configures HDMI playback presence, sets custom link order and optional fixed BE IDs for HDMI capture, creates links, applies codec_conf for CS35L41, fixes platform names, stores context, and registers the card.

## Dependencies
It depends on ASoC, DMI, SOF board helpers, Realtek and Cirrus amp helpers, and ACPI machine data. It imports all three helper namespaces.

## Integration Points
Platform IDs encode RT1308 HDMI capture, CS35L41, and LT6911 HDMI-SSP variants across TGL/ADL/RPL/MTL/ARL/PTL. The helper-generated amp link is completed by `cs35l41_set_dai_link()` or `sof_rt1308_dai_link()`.

## Risks
DMIC suppression depends on both DMI vendor and machine DMIC count. Fixed BE IDs are only applied when HDMI capture SSP mask is present, so topology variants must match that convention. Unsupported amp types fail probe.

## Test and Build Signals
Build requires SOF board-helper, Realtek helper, and Cirrus helper namespaces. Runtime signals include expected link order/ID debug output, correct HDMI-in SSP links, amp DAPM controls, optional HDMI controls, and no invalid amp-type failures.

# Research: sources/linux/sound/soc/intel/boards/sof_board_helpers.c

## Purpose
This file centralizes DAI-link construction for several Intel SOF machine drivers. It turns a `sof_card_private` context into codec, DMIC, iDisp HDMI, speaker amp, Bluetooth offload, HDMI capture, and HDA external codec backend links.

## Important APIs and Data Structures
Key exported APIs are `sof_intel_board_card_late_probe()`, `sof_intel_board_set_dai_link()`, and `sof_intel_board_get_ctx()`. Internal helpers configure each link type: `set_ssp_codec_link()`, `set_dmic_link()`, `set_idisp_hdmi_link()`, `set_ssp_amp_link()`, `set_bt_offload_link()`, `set_hdmi_in_link()`, and `set_hda_codec_link()`. Static DAPM widgets/routes are provided for DMIC and HDA codec paths.

## Control Flow
`sof_intel_board_get_ctx()` detects codec and amp types, decodes quirk fields, and fills default DMIC/HDMI counts. `sof_intel_board_set_dai_link()` computes the expected link count, allocates the DAI-link array, walks the configured link order, assigns BE IDs, and stores pointers to codec and amp links for codec-specific completion by callers. Late probe builds HDMI controls when iDisp codec state and component pointers are available.

## Dependencies
It depends on ASoC, Intel SoC quirk helpers, SOF/HDA HDMI helper code, ACPI codec detection helpers, and the common quirk bit layout from its header. It imports HDA DSP common and ACPI Intel match namespaces.

## Integration Points
Codec-specific board drivers call this helper first, then fill the selected codec/amp link with actual codec components and ops. The generated links are compatible with topology naming such as `SSP%d Pin`, `DMIC01 Pin`, `iDisp%d Pin`, and HDA analog/digital pins.

## Risks
A mismatch between calculated link count and emitted links returns `-EINVAL`, so every custom link order must include all enabled link classes. Link IDs default to array indexes unless overwritten, which can break topologies with fixed BE IDs. The BYT/CHT CPU DAI naming compatibility path must stay aligned with legacy topology names.

## Test and Build Signals
Build signal is the exported `SND_SOC_INTEL_SOF_BOARD_HELPERS` namespace. Runtime signals include successful card registration by client drivers, expected `dev_dbg` link creation messages, correct HDMI controls in late probe, and no link-number mismatch errors.

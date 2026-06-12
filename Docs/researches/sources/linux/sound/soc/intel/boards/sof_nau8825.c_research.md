# Research: sources/linux/sound/soc/intel/boards/sof_nau8825.c

## Purpose
This SOF machine driver supports Nuvoton NAU8825 headset codec boards with optional RT1019P, RT1015P, MAX98360A, MAX98373, or NAU8318 speaker amplifiers.

## Important APIs and Data Structures
The driver uses `sof_card_private`, `sof_intel_board_get_ctx()`, and `sof_intel_board_set_dai_link()`. `sof_nau8825_codec_init()` creates a headset jack with four buttons and attaches it to the codec. `sof_nau8825_hw_params()` configures NAU8825 FLL/PLL from topology BCLK.

## Control Flow
Probe applies platform ID quirks, creates the common context, detects iDisp, builds generic links, fills the NAU8825 codec link, selects an amp helper based on `ctx->amp_type`, updates codec_conf if needed, fixes platform names, stores private data, and registers the card. Late probe disables MAX98373 speaker pins after boot and then delegates HDMI late probe.

## Dependencies
It depends on NAU8825 codec definitions, SOF board helpers, Realtek/Maxim/Nuvoton amp helpers, ASoC jack support, and ACPI machine data.

## Integration Points
Board IDs encode SSP codec/amp ports, HDMI counts, and BT offload ports for ADL/RPL/MTL variants. The common helper creates links; codec-specific helper calls complete the actual codec and amp endpoints.

## Risks
Unsupported amp types fail probe. The hard-coded NAU8825 component name must match ACPI enumeration. MAX98373 requires codec_conf setup and post-boot DAPM pin disabling. Jack button mapping is fixed.

## Test and Build Signals
Build requires the SOF board helper and amplifier helper namespaces. Runtime signals include jack creation, NAU8825 PLL setup, correct amp helper selection, successful platform-name fixup, HDMI controls when applicable, and absence of invalid amp-type logs.

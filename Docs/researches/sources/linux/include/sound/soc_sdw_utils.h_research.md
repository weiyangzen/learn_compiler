# Research: sources/linux/include/sound/soc_sdw_utils.h

## Purpose
Declares shared ASoC SoundWire machine-driver utilities used to describe codec endpoints, build DAI link/component arrays, and coordinate jack, DMIC, speaker-amplifier, HDMI, and codec-init behavior for SoundWire-based audio cards.

## Important APIs/Data Structures
- Structures: `asoc_sdw_codec_info`, `asoc_sdw_dai_info`, `snd_soc_dai_link`, `asoc_sdw_aux_info`, `snd_soc_codec_conf`, `asoc_sdw_mc_private`, `snd_soc_card`, `snd_soc_jack`, `device`, `asoc_sdw_endpoint`, `list_head`, `asoc_sdw_dailink`, and 4 more.
- Functions/helpers: `asoc_sdw_get_codec_info_list_count`, `asoc_sdw_startup`, `asoc_sdw_prepare`, `asoc_sdw_trigger`, `asoc_sdw_hw_params`, `asoc_sdw_hw_free`, `asoc_sdw_shutdown`, `asoc_sdw_mc_dailink_exit_loop`, `asoc_sdw_card_late_probe`, `asoc_sdw_init_dai_link`, `asoc_sdw_init_simple_dai_link`, `asoc_sdw_count_sdw_endpoints`, and 38 more.
- Key macros/constants include `SOC_SDW_UTILS_H`, `SOC_SDW_MAX_DAI_NUM`, `SOC_SDW_MAX_AUX_NUM`, `SOC_SDW_MAX_NO_PROPS`, `SOC_SDW_JACK_JDSRC`, `SOC_SDW_CODEC_SPKR`, `SOC_SDW_SIDECAR_AMPS`, `SOC_SDW_CODEC_MIC`, `SOC_SDW_UNUSED_DAI_ID`, `SOC_SDW_JACK_OUT_DAI_ID`, `SOC_SDW_JACK_IN_DAI_ID`, `SOC_SDW_AMP_OUT_DAI_ID`, `SOC_SDW_AMP_IN_DAI_ID`, `SOC_SDW_DMIC_DAI_ID`, and 3 more.

## Control Flow
Machine drivers populate `struct asoc_sdw_mc_private` and `struct asoc_sdw_codec_info`, call parsing helpers to discover links/codecs, then use init/exit and append helpers while constructing the sound card. The helpers are declarations only here; runtime sequencing is driven by ASoC card probe and link initialization code that includes this header.

## Dependencies
Direct includes: `<sound/soc.h>`, `<sound/soc-acpi.h>`.

## Integration Points
Integrates with ASoC (`snd_soc_card`, `snd_soc_dai_link`, `snd_soc_jack`), SoundWire bus instances, ACPI codec metadata, and machine-specific DAI link construction. The optional `snd_soc_acpi_link_adr` argument makes this a bridge between ACPI link tables and runtime card topology.

## Risks
The header is shared by multiple drivers, so changes to structs, constants, or prototypes can create build breaks or ABI mismatches in consumers. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build coverage comes from compiling the matching ALSA driver and any in-tree consumers. Runtime signals are successful probe/open/close flows and hardware behavior matching the declared constants and callbacks.

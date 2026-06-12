# Research: sources/linux/sound/soc/intel/avs/boards/hdaudio.c

## Purpose
Provides the generic AVS machine driver for enumerated HD-Audio codecs, including HDMI PCM mapping.

## Important APIs/data structures
Important APIs are `avs_create_dai_links()`, `avs_card_hdmi_pcm_at()`, `avs_card_late_probe()`, `avs_probing_link_init()`, the static `probing_link`, and `avs_hdaudio_probe()`. The driver consumes `avs_mach_pdata.codec` pointing at an existing `struct hda_codec`.

## Control flow
Probe verifies that the codec device is still registered, creates a temporary probing DAI link, fills codec/platform components, creates a card, and optionally installs `late_probe` for display codecs. During probing-link init, the codec PCM list is counted and converted into actual DAI links via `snd_soc_add_pcm_runtimes()`. Late probe maps topology HDMI PCM names back to `hda_pcm` converter records and completes codec probing.

## Dependencies
Depends on HDA codec internals, HDMI/i915 HDA support, ASoC dynamic runtime creation, and AVS platform data from HDA board selection.

## Integration points
`board_selection.c` creates one `avs_hdaudio` platform device per detected HDA codec with topology `hda-<vendor>-tplg.bin`. This machine driver bridges legacy HDA codec objects into ASoC card/rtd registration.

## Risks
Codec lifetime is explicitly guarded because the codec can disappear before card probe runs. HDMI mapping assumes topology FE PCM IDs begin with `HDMI` and use 1-based converter indexing. Dynamic link addition is sensitive to codec PCM-list contents.

## Test/build signals
Build requires `SND_SOC_INTEL_AVS_MACH_HDAUDIO` and `SND_SOC_HDA`. Runtime signals include card names `AVS HDMI` or `AVS HD-Audio`, converter mapping logs, topology PCM presence, and no `codec-probing-DAI` binding failures.

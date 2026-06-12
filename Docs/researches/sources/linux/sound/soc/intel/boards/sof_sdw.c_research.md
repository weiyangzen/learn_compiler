# Research: sources/linux/sound/soc/intel/boards/sof_sdw.c

## Purpose
This is the generic Intel SOF SoundWire machine driver. It parses SoundWire endpoint information, applies DMI/SSID quirks, and creates SoundWire, SSP sidecar, DMIC, HDMI, Bluetooth offload, and echo-reference DAI links.

## Important APIs and Data Structures
Global `sof_sdw_quirk` encodes jack-detect, HDMI, PCH DMIC, SSP, BT offload, sidecar amp, speaker, and mic quirks. `struct intel_mc_ctx` stores HDMI state and SoundWire pin indexes. Link creation uses `asoc_sdw_*` utility APIs, `struct asoc_sdw_mc_private`, `struct asoc_sdw_dailink`, `struct asoc_sdw_endpoint`, codec info arrays, and local helpers such as `create_sdw_dailink()`.

## Control Flow
`mc_probe()` allocates contexts, sets card callbacks, applies PCI SSID and DMI quirks plus optional override, resets codec amp counters, creates all DAI links, builds component strings, and registers the card. `sof_card_dai_links_create()` counts/parse SDW endpoints, discovers optional SSP codec info, detects iDisp, derives DMIC/HDMI/BT counts, allocates codec_conf and links, then creates SDW, SSP, DMIC, HDMI, BT, and final echo-reference links.

## Dependencies
The driver depends on SoundWire kernel APIs, `sound/soc_sdw_utils.h` helper infrastructure, ASoC, ACPI machine data, DMI, PCI SSID quirks, HDA HDMI helpers, and RT711 jack-detect constants.

## Integration Points
It integrates with SoundWire ACPI endpoint descriptions and codec-info tables provided by the SoundWire utility layer. It calls `sof_sdw_hdmi_init()`/late probe for HDMI, `asoc_sdw_card_late_probe()` for codec late setup, and ignores HDMI FE links when no iDisp codec exists.

## Risks
The DMI quirk table is large and overlapping; wrong quirk selection can add or omit DMIC/HDMI/BT/sidecar links. Endpoint parsing and codec_conf pointer advancement must stay balanced, guarded only by `WARN_ON`. Deprecated quirks are logged as unsupported. Link IDs depend on codec endpoint DAI information and maximum used BE ID.

## Test and Build Signals
Build requires `SND_SOC_SDW_UTILS` and HDA DSP common namespaces. Runtime validation includes correct quirk logs, expected DAI-link count debug output, successful SDW endpoint parsing, registered HDMI controls when iDisp exists, component strings such as `cfg-amp` and `cfg-mics`, and proper cleanup through `asoc_sdw_mc_dailink_exit_loop()`.

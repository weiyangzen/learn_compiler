# Research: sources/linux/sound/soc/intel/boards/cht_bsw_rt5645.c

## Purpose
This Cherrytrail/Braswell machine driver supports RT5645, RT5650, and related ACPI IDs. It selects the appropriate card topology, handles SSP2/SSP0 and AIF1/AIF2 quirks, configures platform MCLK, ASRC, jack detection, and separate RT5645/RT5650 DAPM route sets.

## Important APIs/Data Structures
- `struct cht_acpi_card` maps codec ACPI IDs to codec type and card.
- `struct cht_mc_private` stores jack state, selected ACPI card, and MCLK.
- Quirk bits encode `SSP2_AIF2`, `SSP0_AIF1`, `SSP0_AIF2`, and `PMC_PLT_CLK_0`.
- `snd_soc_cards` maps `10EC5640`, `10EC5645`, `10EC5648`, `10EC3270`, and `10EC5650`.
- `cht_dailink` defines media/deep-buffer FEs plus a mutable `SSP2-Codec` BE.

## Control Flow
Probe finds a supported codec HID, rewrites the DAI link codec name from ACPI, gets the codec physical device for component metadata, detects Baytrail-CR-style routing via `CHAN`, applies DMI quirks, mutates codec DAI and CPU DAI for AIF2/SSP0, fixes platform names, gets the selected PMC clock, stores private data, applies SOF or legacy names, optionally installs PM ops, and registers the selected card. BE init selects ASRC source, adds quirk-selected SSP routes, creates headset jack with button support for RT5650, sets RT5645 jack detection, and resets MCLK rate. BE fixup uses 16-bit I2S for SSP0 and 24-bit TDM/DSP-style formatting for SSP2.

## Dependencies
The file depends on ACPI, DMI, clocks, RT5645 codec APIs, SST Atom controls, and Intel SoC quirk helpers.

## Integration Points
It integrates with ACPI HID discovery, ACPI `CHAN` routing, `rt5645_components(codec_dev)` metadata, and SOF card naming. Kconfig selects `SND_SOC_RT5645`.

## Risks
Static card and DAI-link mutation assumes a single active instance. RT5650 and RT5645 share much of the flow but use different card route tables and jack capabilities. The local source shows likely syntax/build anomalies: duplicated `.matches = {` in the DMI quirk table and duplicated `struct acpi_chan_package` declaration.

## Test/Build Signals
Compile should validate the DMI table and duplicate struct declaration. Runtime tests should verify codec HID selection, component metadata, SSP0/SSP2 fixups, ASRC source selection, MCLK selection, jack reporting, and SOF versus legacy names.

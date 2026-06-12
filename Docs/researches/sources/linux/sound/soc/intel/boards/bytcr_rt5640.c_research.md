# Research: sources/linux/sound/soc/intel/boards/bytcr_rt5640.c

## Purpose
This is the large Baytrail/Baytrail-CR RT5640 machine driver. It covers many tablet and board variants by combining DMI quirks, ACPI CHAN routing, codec software-node properties, optional MCLK, SSP0/SSP2 and AIF1/AIF2 routing, jack detection, speaker/lineout variants, and special HP ElitePad dual-jack handling.

## Important APIs/Data Structures
- `struct byt_rt5640_private` stores jack state, RT5640 jack data, optional headset-mic GPIO, MCLK, and codec device reference.
- Quirk bits encode input map, jack-detect source, over-current parameters, speaker layout, mic differential mode, SSP/AIF routing, MCLK frequency, lineout/headset2 behavior, AMCR0F28 use, and swapped speakers.
- `byt_rt5640_quirk_table` is a large DMI table for board-specific routing.
- `byt_rt5640_dais` defines media/deep-buffer FEs and one mutable `SSP2-Codec` BE whose CPU DAI and codec DAI can be rewritten by quirks.

## Control Flow
Probe resolves the codec ACPI device, with a fallback to `i2c-rt5640` for broken Android tablet DSDTs. It detects Baytrail-CR, reads ACPI `CHAN` routing where available, applies defaults, DMI quirks, and module override, installs special HP ElitePad GPIO mappings if needed, adds codec software-node properties before card registration, mutates codec DAI/AIF and CPU SSP names according to quirks, obtains optional MCLK, builds `components` and optional long-name strings, fixes platform names, applies SOF naming/PM ops, and registers the card. BE init adds controls and route maps selected by quirks, configures ASRC, MCLK, speaker/lineout maps, and jack detection. Suspend/resume detaches and reattaches codec jack detection. Exit frees special dual-jack GPIOs.

## Dependencies
The driver depends on ACPI, DMI, GPIO, I2C device lookup, clocks, input keys, RT5640 codec APIs, SST Atom controls, and Intel SoC quirk helpers.

## Integration Points
It integrates with `mach->id` and `mach->mach_params.platform`, RT5640 codec software-node properties, ACPI `CHAN` packages, optional `AMCR0F28` GPIO/IRQ resources, and userspace UCM through `card.components` and optional long card names.

## Risks
The driver is highly stateful: `byt_rt5640_quirk`, DAI-link component names, and CPU DAI names are global/static, so the design assumes one probed card. Incorrect quirk selection can produce invalid SSP/AIF combinations; `log_quirks()` reports several invalid-routing cases but does not itself abort. GPIO and fallback codec-device paths require careful reference cleanup. The local source also shows duplicated text in comments and one duplicated `.matches = {` line in the DMI table, which should be treated as a compile/build-review signal.

## Test/Build Signals
Compile should verify the large DMI table syntax and RT5640 codec API use. Runtime validation should check quirk log output, `components` string, 48 kHz FE constraint, SSP0 S16_LE versus SSP2 S24_LE fixups, MCLK fallback behavior, jack detection including suspend/resume, and special HP ElitePad dual-jack GPIO add/free paths.

# Research: sources/linux/sound/soc/intel/boards/sof_ti_common.c

## Purpose
This file provides a shared Texas Instruments TAS2563 amplifier helper for Intel SOF machine drivers.

## Important APIs and Data Structures
The exported API is `sof_tas2563_dai_link()`. Static arrays define one speaker DAPM control, widget, route, and DAI-link component for a single TAS2563 management device.

## Control Flow
The helper fills the caller-provided DAI link with codec component information and an init callback. The init callback adds the `Spk` widget, DAPM pin switch, and route to `OUT`.

## Dependencies
It depends on ASoC, SOF headers, and constants from `sof_ti_common.h`. The comments note that one TAS2563 device may manage multiple physical devices.

## Integration Points
`sof_rt5682.c` calls this helper when ACPI amp detection selects `CODEC_TAS2563`.

## Risks
The helper models only one codec component and one speaker endpoint, so richer TAS2563 multi-device topologies may need additional controls. The route assumes codec output `OUT`.

## Test and Build Signals
Build requires the exported namespace `SND_SOC_INTEL_SOF_TI_COMMON`. Runtime signals include creation of the `Spk` DAPM control and a DAI link to `i2c-<TAS2563 HID>:00`.

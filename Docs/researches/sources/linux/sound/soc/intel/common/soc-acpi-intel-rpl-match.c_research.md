# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-rpl-match.c

## Purpose
This file provides Raptor Lake ACPI matches for direct SSP/I2S codec machines and SoundWire topologies.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_rpl_machines` and `snd_soc_acpi_intel_rpl_sdw_machines`. Direct entries cover Max98357A/RT5682, RT5682 with HDMI companion, ES83x6 with HDMI companion, generic CS42L42/DA7219/NAU8825/RT5682 defaults, and LT6911 HDMI SSP. SoundWire data includes RT711/RT711-SDCA, RT1316/RT1318, RT714, CS42L43, and multiple link-layout arrays.

## Control Flow
Direct matching uses ACPI IDs, codec-list quirks, and topology quirk masks. SoundWire matching scans from specific CS42L43 and 3-in-1 layouts through RVP/default entries, selecting `sof_sdw` topology files keyed by active links.

## Dependencies
It includes Intel ASoC ACPI match and SSP common headers. It depends on shared codec HID constants, topology quirk masks, and SoundWire ADR structures.

## Integration Points
The arrays are linked into the common Intel match module and consumed by SOF/SST probe selection. SoundWire entries use the generic `sof_sdw` machine driver.

## Risks
RPL inherits many ADL-style layouts, so topology naming and link-mask comments must stay synchronized. Generic default entries can shadow more specific entries if reordered. Codec-list quirks require reliable companion-device ACPI enumeration.

## Test/Build Signals
Build signals include exported RPL arrays. Runtime signals include direct RPL codec match, correct SoundWire layout selection, and successful load of `sof-rpl-*` topology files.

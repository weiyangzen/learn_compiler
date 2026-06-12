# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-arl-match.c

## Purpose
This file defines Arrow Lake ACPI machine matches for Intel ASoC, covering SSP/I2S codec arrangements and SoundWire topologies built around Cirrus and Realtek codecs.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_arl_machines` and `snd_soc_acpi_intel_arl_sdw_machines`. It defines endpoint and ADR tables for CS42L43, CS35L56, RT711/RT711-SDCA, RT722, RT1316, and RT1320 combinations, plus codec-list helpers for ESSX83x6, RT5682, and LT6911 HDMI.

## Control Flow
Machine matching is table-driven. SSP entries select ARL-specific machine drivers/topologies for ES83x6, RT5682, and LT6911 HDMI. SoundWire entries match active-link masks and ADR devices, with more specific CS42L43/CS35L56 layouts preceding RT711/RT722 RVP-style layouts.

## Dependencies
It includes `sound/soc-acpi.h`, `sound/soc-acpi-intel-match.h`, `sound/soc-acpi-intel-ssp-common.h`, and `sof-function-topology-lib.h`. It depends on shared ACPI HID constants, codec-list matching, and SoundWire ADR structures.

## Integration Points
The exported arrays plug into the Intel common match object. SOF SoundWire machine driver `sof_sdw` consumes the `links` arrays and topology filenames; SSP machine drivers consume `drv_name`, codec quirk data, and topology quirk masks.

## Risks
Several entries intentionally share topology filenames with slightly different physical CS35L56 arrangements; ordering and ADR descriptions must distinguish them. `machine_quirk` codec-list entries for HDMI companion devices must only match when the companion codec is actually present. Incorrect endpoint group IDs can mis-map speakers.

## Test/Build Signals
Build signals include successful references to the SOF function topology helper and exported ARL arrays. Runtime signals include correct selection for ARL ES83x6/RT5682/HDMI systems and SoundWire link-mask matches that load the intended `sof-arl-*` topology.

# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-adl-match.c

## Purpose
This file provides Alder Lake ACPI machine-match tables for Intel ASoC. It covers direct I2S/SSP codec matches and SoundWire link-address topologies for ADL/ADL-P style platforms.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_adl_machines` and `snd_soc_acpi_intel_adl_sdw_machines`. Supporting data includes `snd_soc_acpi_codecs` lists for ESSX83x6, Max98357A, RT5682/RT5682S, RT1019P, and LT6911 HDMI, plus many `snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, and `snd_soc_acpi_link_adr` tables for RT711/RT711-SDCA, RT1308, RT1316, RT714, CS42L43, CS35L56, RT5682, and MX8373 combinations.

## Control Flow
The file has declarative control flow: Intel machine selection code scans exported arrays in order. I2S entries match codec ACPI HIDs or codec-list quirks and select `drv_name` plus SOF topology. SoundWire entries match `link_mask` and link ADR descriptions, then bind to `sof_sdw` with topology names that encode the link layout.

## Dependencies
It includes `sound/soc-acpi.h`, `sound/soc-acpi-intel-match.h`, and `sound/soc-acpi-intel-ssp-common.h`. It depends on ACPI HID constants and topology quirk masks provided by those headers.

## Integration Points
The exported arrays are linked by the Intel common match module and consumed by Intel SOF/SST probe code. The SoundWire tables are also a reference point for later RPL-style layouts that reuse similar Realtek and Cirrus endpoint grouping conventions.

## Risks
Ordering matters, especially for specific SoundWire link masks before generic RVP/default matches. Topology filenames must match available SOF topology files and the physical codec/link arrangement. Endpoint aggregation/group IDs must align with machine-driver expectations for speaker pairing and multi-function devices.

## Test/Build Signals
Build signals include successful export of both ADL arrays and resolution of HID/topology quirk constants. Runtime signals include correct machine selection for ADL I2S codecs, SoundWire enumeration matching the expected `link_mask`, and loading the named SOF topology without fallback errors.

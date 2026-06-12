# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-cml-match.c

## Purpose
This file defines Comet Lake ACPI matches for both direct SSP/I2S codec machines and SoundWire topologies.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_cml_machines` and `snd_soc_acpi_intel_cml_sdw_machines`. I2S entries cover RT5682, RT1011/RT1015/RT1015P, Max98357A, DA7219, ESSX83x6, and HDA/DMIC topology quirk cases. SoundWire data defines endpoint/ADR/link arrays such as `cml_rvp`, `cml_3_in_1_default`, `cml_3_in_1_mono_amp`, and `cml_3_in_1_sdca`.

## Control Flow
The Intel match layer scans I2S entries first where configured, applying codec-list quirks and topology quirk masks. SoundWire matching uses link masks and ADR arrays to select `sof_sdw` topology files for RVP and 3-in-1 configurations.

## Dependencies
It uses `sound/soc-acpi.h`, `sound/soc-acpi-intel-match.h`, and SoundWire mockup/common match definitions available through included headers. It depends on SOF topology naming and codec ACPI IDs.

## Integration Points
The exported arrays are linked into the common Intel match module and used by SOF/SST probe logic. SoundWire link descriptions integrate with the generic `sof_sdw` machine driver.

## Risks
Topology quirk masks derive topology filenames at runtime for some entries, so the base string must be correct. SoundWire ordering must prefer precise 3-in-1 layouts before generic matches. Codec-list companion matches can fail if firmware omits amplifier devices.

## Test/Build Signals
Build signals include both exported arrays resolving. Runtime signals include correct CML codec selection, SoundWire link-mask matching for RVP/3-in-1 boards, and successful loading of `sof-cml-*` topologies.

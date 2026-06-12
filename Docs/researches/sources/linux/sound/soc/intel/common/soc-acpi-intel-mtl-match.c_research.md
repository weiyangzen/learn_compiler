# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-mtl-match.c

## Purpose
This file defines Meteor Lake ACPI match tables for SSP/I2S and extensive SoundWire configurations.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_mtl_machines` and `snd_soc_acpi_intel_mtl_sdw_machines`. Direct entries cover RT5682, ES83x6, NAU/CS/DA/RT headset codecs, LT6911 HDMI, and topology-quirk-driven defaults. SoundWire tables cover RT712/RT713/RT714/RT722, RT1316/RT1318, RT1712/RT1713, CS42L43, CS35L56/CS35L63, TAS2783, Max98373, and mockup-style RVP layouts. It imports the `SND_SOC_ACPI_INTEL_SDCA_QUIRKS` namespace.

## Control Flow
The direct table is scanned for ACPI IDs and codec-list quirks. The SoundWire table matches active link masks and ADR arrays; several RT712 VB layouts use `snd_soc_acpi_intel_sdca_is_device_rt712_vb` to filter entries. Ordering places many specific multi-codec layouts before simpler one-link/default entries.

## Dependencies
It includes Intel ASoC ACPI match headers, SSP common helpers, SoundWire ADR definitions, and SDCA quirk support. Topology filenames are SOF contracts.

## Integration Points
The exported arrays feed common Intel matching. The SoundWire entries select the generic `sof_sdw` driver and encode board topology through link arrays and topology filenames. The SDCA helper integrates with `soc-acpi-intel-sdca-quirks.c`.

## Risks
This is a high-density table; moving entries can cause broad regressions by changing first-match behavior. Several topology names are reused for compatible but distinct amplifier counts or feedback layouts, so comments and ADR arrays must stay aligned. Missing namespace import or disabled SDCA quirk support can break VB-filtered entries.

## Test/Build Signals
Build signals include exported MTL arrays and successful namespace import for SDCA quirks. Runtime signals include correct SoundWire match for multi-link MTL boards, VB checks behaving as intended, and `sof-mtl-*` topology load with matching codec endpoints.

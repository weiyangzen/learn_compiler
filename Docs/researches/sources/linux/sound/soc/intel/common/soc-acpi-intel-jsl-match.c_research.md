# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-jsl-match.c

## Purpose
This file provides Jasper Lake ACPI machine matches for Intel ASoC, mostly SSP/I2S codec and amplifier combinations.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_jsl_machines`. Codec-list helpers cover ESSX83x6, Max98373, RT1015, RT1015P, Max98360A, RT5650, and RT5682/RT5682S variants. Table entries select JSL machine drivers and SOF topologies for those combinations.

## Control Flow
Machine selection scans the table in order. Entries may use codec-list quirks to require companion speaker amps or headphone codecs before accepting a match. Comments warn that new entries must be ordered to avoid less-specific matches stealing devices.

## Dependencies
It includes Intel ASoC ACPI match headers and relies on shared codec-list quirk logic and topology quirk masks.

## Integration Points
The exported JSL array is linked into the common Intel match module. Selected entries map ACPI codec discovery to SOF topology and machine-driver names.

## Risks
Ordering is a primary risk because multiple entries can involve the same primary headset codec with different amplifiers. Runtime-generated topology suffixes must match the quirk mask and actual board wiring.

## Test/Build Signals
Build signal is exported `snd_soc_acpi_intel_jsl_machines`. Runtime signals include correct selection for RT5682-plus-amp combinations and successful loading of `sof-jsl-*` topologies.

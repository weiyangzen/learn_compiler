# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-glk-match.c

## Purpose
This file provides Gemini Lake ACPI machine matches for Intel ASoC.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_glk_machines`. The table includes DA7219 with Max98357A, RT5682, ESSX83x6, and other codec-specific SOF topology entries. Codec-list helpers gate matches that require companion devices such as amplifiers.

## Control Flow
The match table is scanned in order, with direct `.id` entries matching single codec ACPI IDs and `.machine_quirk = snd_soc_acpi_codec_list` entries requiring companion codec-list data before accepting a machine.

## Dependencies
It includes Intel ASoC ACPI match headers and relies on codec-list matching helpers plus SOF topology naming. Some entries use runtime topology suffix generation through quirk masks.

## Integration Points
The exported GLK array is part of the common Intel match module. Selected entries map ACPI codec discovery to SOF machine drivers and topology files.

## Risks
Companion codec-list matches depend on complete ACPI enumeration. Runtime-suffixed topology bases must stay aligned with the quirk masks. The table has no SoundWire companion array in this listed file.

## Test/Build Signals
Build signal is successful export of `snd_soc_acpi_intel_glk_machines`. Runtime signals include expected GLK codec matching and successful loading of `sof-glk-*` topologies.

# Research: sources/linux/sound/soc/soc-acpi.c

## Purpose
This file provides ASoC ACPI machine-selection and SoundWire link-matching helpers. It finds machine descriptors by ACPI IDs or companion codec IDs, extracts ACPI packages, validates codec lists, and checks whether SoundWire slaves described by ACPI are present.

## Important APIs/Data Structures
- `snd_soc_acpi_id_present()` checks `machine->id` and optional `comp_ids`.
- `snd_soc_acpi_find_machine()` iterates machine tables and applies optional machine quirks.
- `snd_soc_acpi_find_package_from_hid()` searches ACPI devices by HID and extracts a named package into caller state.
- `snd_soc_acpi_codec_list()` validates that all codecs in quirk data are present.
- `snd_soc_acpi_sdw_link_slaves_found()` compares expected ACPI SoundWire addresses with reported peripherals.

## Control Flow
Machine selection scans until an empty terminator, returns the first present machine, and lets `machine_quirk` substitute or reject it. Package lookup uses `acpi_get_devices()` with a callback that evaluates a typed package, validates count, extracts fields, and terminates on success. SoundWire matching counts identical expected and reported parts per link and uses unique IDs only when duplicate devices exist.

## Dependencies
Depends on Linux ACPI presence/evaluation APIs, ASoC ACPI descriptors, and SoundWire address macros/types.

## Integration Points
Generic and platform-specific ASoC machine drivers use these helpers before constructing cards. The SoundWire slave check feeds the same ACPI link descriptors later parsed by SoundWire utility code in `soc_sdw_utils.c`.

## Risks
`snd_soc_acpi_id_present()` mutates `machine->id` when a companion codec matches, so tables are not purely const at runtime. SoundWire matching depends on firmware-reported counts and unique IDs; duplicate devices with missing unique IDs can fail matching. Package extraction silently ignores malformed packages.

## Test/Build Signals
Runtime signals include correct machine selection, successful package extraction with `ctx->data_valid`, and debug messages showing found or skipped SoundWire parts. Build requires ACPI and SoundWire descriptor definitions.

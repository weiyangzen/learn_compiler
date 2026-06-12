# Research: sources/linux/include/sound/soc-acpi.h

## Purpose
This header defines the ASoC ACPI machine-description contract used to match firmware-enumerated audio hardware to machine drivers, topology files, SoundWire link layouts, codec lists, and platform-specific parameters.

## Important APIs and Data Structures
`struct snd_soc_acpi_package_context` tracks ACPI package lookup state. `struct snd_soc_acpi_mach_params` carries platform, codec mask, digital mic count, SoundWire/I2S/BT link masks, DAI drivers, and optional PCI subsystem IDs. `struct snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, and `snd_soc_acpi_link_adr` describe SoundWire `_ADR` devices and endpoints. `struct snd_soc_acpi_mach` is the core match descriptor with ACPI ID/UID, compatible codecs, link data, driver/firmware/topology names, quirks, runtime pdata, SOF topology fields, and optional split-topology callback. `struct snd_soc_acpi_codecs` holds secondary codec IDs. APIs include ACPI machine/package/codec-list lookup, SOF-parent detection, and SoundWire slave presence checking.

## Control Flow
Platform code selects a table of `snd_soc_acpi_mach` entries and searches it when ACPI is enabled. Additional package, codec-list, quirk, machine-check, SoundWire-link, and topology callback data refine the selected entry. Disabled ACPI builds inline the search helpers to return no match.

## Dependencies
The header depends on ACPI types, module device tables, SoundWire descriptors, ASoC core structures, and `CONFIG_ACPI`. SoundWire matching uses `struct sdw_peripherals` and `_ADR` link descriptors.

## Integration Points
It is the common match layer for Intel and other ACPI-enumerated ASoC platforms. It feeds machine-driver binding, firmware/topology file naming, SoundWire link discovery, SOF integration, digital microphone/link configuration, and codec quirk handling.

## Risks
Machine entries are hardware policy data, so stale IDs, link masks, or topology filenames can bind the wrong card or fail audio initialization. ACPI-disabled stubs silently return no match. The split-topology callback must manage returned file lists and best-effort behavior consistently with the card and machine descriptor.

## Test and Build Signals
Build signals include ACPI-enabled and disabled configurations compiling. Runtime signals include correct machine entry selection from ACPI ID/UID and codec lists, matching SoundWire link/slave detection, valid SOF parent identification, and topology filenames that exist for detected board variants.

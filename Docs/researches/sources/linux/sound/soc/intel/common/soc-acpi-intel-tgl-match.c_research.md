# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-tgl-match.c

## Purpose

This file describes Tiger Lake ACPI machine-match data for SSP and SoundWire audio configurations, including codec HIDs, SoundWire address/link layouts, endpoint aggregation, and SOF topology filenames.

## Important APIs and Data Structures

- `snd_soc_acpi_intel_tgl_machines[]` exports SSP/ACPI machine entries for ES83xx, RT5682/RT5682S, and RT1308 HDMI SSP layouts.
- `snd_soc_acpi_intel_tgl_sdw_machines[]` exports SoundWire machine entries for RT711/RT1308/RT715, SDCA RT711/RT1316/RT714, RT712, CS42L43/CS35L56, mockup, Chromebook, HP, and UP Extreme style layouts.
- Numerous `struct snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, `snd_soc_acpi_link_adr`, and `snd_soc_acpi_codecs` tables encode endpoint grouping, ADRs, link masks, name prefixes, and matching codecs.

## Control Flow

There is no procedural probe logic. The ACPI/SOF matching core scans exported arrays in order, compares IDs or SoundWire link/address information, and uses the selected entry's `drv_name`, `links`, `link_mask`, quirks, and `sof_tplg_filename`.

## Dependencies

The tables depend on `sound/soc-acpi.h`, `sound/soc-acpi-intel-match.h`, `sound/soc-acpi-intel-ssp-common.h`, and `soc-acpi-intel-sdw-mockup-match.h`.

## Integration Points

The exported arrays integrate Tiger Lake firmware enumeration with the `sof_sdw` machine driver, SSP machine drivers, SoundWire codec drivers, SOF topology loading, and Intel topology quirk handling.

## Risks

Table order is functional because more specific layouts must match before broad fallbacks. Wrong ADRs, masks, endpoint grouping, or prefixes can break codec binding or speaker aggregation. Comments note BIOSes that enable extra links, so apparently odd masks may be intentional compatibility behavior.

## Test and Build Signals

Build signals are references to both exported arrays from Intel ACPI match code. Runtime signals include matched SOF machine driver names, topology filenames such as `sof-tgl-rt711-rt1308-rt715.tplg`, and successful SoundWire enumeration for the listed ADR devices.

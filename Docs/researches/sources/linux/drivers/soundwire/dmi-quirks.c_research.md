# Research: sources/linux/drivers/soundwire/dmi-quirks.c

## Purpose
This file provides DMI-based SoundWire `_ADR` remapping quirks for systems whose firmware exposes incorrect SoundWire device addresses or link assignments.

## Important APIs and Data Structures
- `struct adr_remap` maps a firmware-provided `adr` value to a corrected `remapped_adr`.
- Static remap tables cover initial Intel Tiger Lake BIOSes, Dell SKU `0A3E`, HP Omen 16, and Intel Rooks County systems.
- `adr_remap_quirk_table[]` is a `struct dmi_system_id` table tying system DMI matches to remap tables.
- `sdw_dmi_override_adr(struct sdw_bus *bus, u64 addr)` is the exported local helper declared in `bus.h`.

## Control Flow
When called with a SoundWire address, `sdw_dmi_override_adr()` checks the first matching DMI system entry. If a quirk applies, it scans that entry's remap table and replaces the address when an exact match is found. If no DMI entry or address entry matches, the original address is returned.

## Dependencies
The file depends on Linux DMI matching and SoundWire bus/device types. It is compiled into the Intel SoundWire module according to the local Makefile.

## Integration Points
- ACPI discovery code can call this helper before creating or matching SoundWire slaves.
- Remapping is logged through the SoundWire bus device for debugging.
- The quirk tables compensate for firmware defects without changing slave drivers.

## Risks
- `dmi_first_match()` uses only the first matching system entry, so overlapping DMI matches must be ordered carefully.
- Exact address matching means new firmware variants with slightly different bad addresses will not be fixed.
- Remapping incorrect addresses can cause the wrong codec driver or link to be used, so table entries must be tightly scoped.
- The helper is Intel-focused but declared in the shared bus header.

## Test and Build Signals
- Build coverage comes through the Intel SoundWire module.
- DMI table tests should validate representative matches for HP, Intel, Dell, and Avell entries.
- Discovery testing should confirm that expected bad `_ADR` values are remapped and non-quirked systems remain unchanged.

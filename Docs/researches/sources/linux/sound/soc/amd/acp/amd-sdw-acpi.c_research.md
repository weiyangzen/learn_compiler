# Research: sources/linux/sound/soc/amd/acp/amd-sdw-acpi.c

## Purpose
This file provides an AMD SoundWire ACPI scan helper. It reads ACPI firmware properties to determine which SoundWire manager links are present and records the resulting link mask.

## Important APIs/Data Structures
The exported function is `amd_sdw_scan_controller(struct sdw_amd_acpi_info *info)` in namespace `SND_AMD_SOUNDWIRE_ACPI`. It uses `struct sdw_amd_acpi_info` fields including ACPI handle, maximum count, and output `link_mask`.

## Control Flow
The helper fetches the ACPI device for `info->handle`, reads the `mipi-sdw-manager-list` property into a bitmap, counts set bits, checks the count against the provided maximum, rejects zero-manager systems, and writes `info->link_mask` on success.

## Dependencies
It depends on ACPI helpers, fwnode property reads, bit operations, SoundWire AMD types, and Linux device logging.

## Integration Points
SoundWire controller discovery code can call this helper before selecting ACP SoundWire machine tables. The link mask it returns must align with the link masks in ACP63/ACP70 ACPI match tables.

## Risks
Firmware property absence, zero link masks, or counts above `info->count` all return `-EINVAL`. The function trusts the caller-provided maximum and does not sanitize `info` itself beyond ACPI handle use.

## Test/Build Signals
Build requires `linux/soundwire/sdw_amd.h`. Runtime signals include debug logs reporting manager count and successful downstream SoundWire machine matching using the returned link mask.

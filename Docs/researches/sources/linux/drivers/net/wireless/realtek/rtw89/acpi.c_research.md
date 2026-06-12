# Research: sources/linux/drivers/net/wireless/realtek/rtw89/acpi.c

## Purpose
This file implements rtw89 ACPI integration for platform policy data. It evaluates Realtek DSM functions and ACPI methods, flattens ACPI objects, validates policy buffers/signatures, loads 6 GHz/TAS/regulatory policies, reads RTAG antenna gain, maps SAR subbands, recognizes multiple static/dynamic SAR table formats, applies geographic SAR deltas, and maintains dynamic SAR table selection indicators.

## Important APIs/Data Structures
- `rtw89_guid` identifies the Realtek ACPI DSM interface.
- `rtw89_acpi_evaluate_dsm()` dispatches DSM results to integer or structured policy parsers.
- Policy parsers include 6 GHz base policy, 6 GHz SP/VLP support, TAS enable, and regulatory-rules enable buffers.
- `rtw89_acpi_evaluate_rtag()` reads the `RTAG` method into `struct rtw89_acpi_rtag_result`.
- SAR APIs include `rtw89_acpi_sar_get_subband()`, `rtw89_acpi_sar_subband_to_band()`, `rtw89_acpi_evaluate_dynamic_sar_indicator()`, and `rtw89_acpi_evaluate_sar()`.
- Recognition tables pair customer IDs/revisions/table sizes with load functions, RF-path-to-antenna mapping, normalization, and geographic SAR handlers.

## Control Flow
Generic method evaluation finds an ACPI handle, evaluates the method, recursively flattens integer/buffer/package objects into a byte buffer, and returns length-tagged data. DSM evaluation calls `acpi_evaluate_dsm()` and dispatches by function ID. Static SAR evaluation reads the static method, validates header and table size, loads one table, and copies it to every regulatory domain. Dynamic SAR reads a header with table count, recognizes the format, loads each table, then later reads an indicator method that selects table indexes per RF path. Geographic SAR evaluation optionally adjusts each table/domain entry using HP or RT format data and regulation-to-index mapping. Final SAR evaluation prefers static SAR, falls back to dynamic SAR, applies geographic SAR, configures downgrade/indicator metadata based on customer ID, and initializes table selection.

## Dependencies
The file depends on Linux ACPI and UUID APIs, rtw89 ACPI structure definitions from `acpi.h`, debug/hex dump helpers, regulatory enums, SAR constants, RF path enums, endian helpers, allocation helpers, and kernel flexible-array allocation utilities.

## Integration Points
rtw89 regulatory/SAR setup calls these APIs to import OEM/platform power policy. DSM policy results feed 6 GHz behavior, TAS, and regulatory-rule decisions elsewhere in the driver. The Makefile links this file into `rtw89_core`.

## Risks
ACPI data is firmware-controlled and must be length/signature validated; this file contains many guards, but any structure-size drift between BIOS tables and driver definitions will reject policy or misapply power limits. Dynamic SAR divides payload length by table count, so zero or inconsistent counts would be dangerous if not constrained by recognition checks. Frequency/subband mapping has explicit fallthrough defaults that log and map unhandled values to 2 GHz. Geographic adjustments clamp values but depend on correct regulatory-domain mapping.

## Test/Build Signals
Signals include successful `rtw89_core` build with ACPI enabled, debug logs for ACPI method/DSM availability, accepted/rejected policy buffers with correct signatures, valid SAR table recognition for HP/RT legacy and 6 GHz formats, dynamic SAR indicator change detection, and measured regulatory/SAR power behavior matching platform policy.

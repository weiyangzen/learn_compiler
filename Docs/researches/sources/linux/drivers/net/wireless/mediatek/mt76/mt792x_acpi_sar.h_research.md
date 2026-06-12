# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.h

## Purpose
This header defines the ACPI SAR and country-list table layouts consumed by MT792x ACPI parsing. It names ACPI methods, table size limits, the invalid MTCL marker, and packed structures for dynamic SAR, geographic SAR, country lists, flags, and the owning `mt792x_acpi_sar` container.

## Important APIs/Data Structures
Important definitions include `MT792x_ACPI_MTCL`, `MT792x_ACPI_MTDS`, `MT792x_ACPI_MTGS`, `MT792x_ACPI_MTFG`, `MT792X_ACPI_MTCL_INVALID`, `mt792x_asar_dyn(_v2)`, `mt792x_asar_geo(_v2)`, `mt792x_asar_cl`, `mt792x_asar_cl_v3`, `mt792x_asar_fg`, and `mt792x_acpi_sar`.

## Control Flow
No code executes here. The packed layouts guide `mt792x_acpi_sar.c` when it validates method lengths, selects table version, and interprets per-band/per-country power policy.

## Dependencies
It relies on kernel packed-structure conventions and flexible-array support. `mt792x_acpi_sar.c` includes it indirectly via `mt792x.h`.

## Integration Points
The `mt792x_acpi_sar` container is stored in `mt792x_phy.acpisar` when ACPI is enabled. Regulatory code later queries MTCL configuration through the parsed country-list fields.

## Risks
Packed layout and field ordering must match platform ACPI byte streams exactly. The header guard name still says `__MT7921_ACPI_SAR_H`, but it guards MT792x shared content; renaming would be cosmetic unless include identity matters.

## Test/Build Signals
Compile signals include successful parsing code against all structure members. Runtime signals are table validation success for supported versions and correct fallback to invalid/no-op behavior for missing or malformed tables.

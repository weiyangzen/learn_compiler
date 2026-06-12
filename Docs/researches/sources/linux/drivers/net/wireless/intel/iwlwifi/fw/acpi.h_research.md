# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/acpi.h

## Purpose

This header defines the iwlwifi ACPI method names, table dimensions, revision-specific data sizes, DSM constants, product-reset structures, and public ACPI reader API. It also provides non-ACPI stubs when `CONFIG_ACPI` is disabled.

## Important APIs/data structures

- Method constants include WRDS, EWRD, WGDS, WRDD, SPLC, ECKV, PPAG, WTAS, WPFC, GLAI, WBEM, and DSBR.
- Size macros describe SAR, geo, PPAG, TAS, PHY filter, and simple two-word table layouts.
- DSM constants cover the public ACPI DSM revision and an internal product-reset DSM command format.
- Function declarations expose all ACPI readers implemented in `acpi.c`.
- Stub inline functions return neutral defaults such as `-ENOENT`, `0`, or `1` depending on caller expectations when ACPI support is absent.

## Control flow

The header has compile-time control flow through `#ifdef CONFIG_ACPI`. With ACPI enabled it declares external functions; otherwise it compiles inline fallbacks so callers can unconditionally invoke the ACPI API without scattering configuration checks.

## Dependencies

It includes Linux ACPI definitions plus iwlwifi regulatory, firmware image, and transport declarations. Several macros rely on constants such as `IWL_WTAS_BLACK_LIST_MAX` and firmware runtime types declared elsewhere.

## Integration points

Firmware runtime and regulatory setup code include this header to query BIOS-provided power, country, SAR, TAS, geo, PPAG, and feature configuration. The fallback stubs define the behavior expected by callers on non-ACPI platforms.

## Risks

The revision-size macros must match BIOS and firmware ABI expectations exactly; off-by-one sizes cause valid packages to be rejected or malformed packages to be accepted. Stub return values are part of caller control flow, so changing them can alter behavior on non-ACPI builds.

## Test/build signals

Build signals include successful compilation with and without `CONFIG_ACPI`. Runtime signals are platform-specific: ACPI builds should load and log supported tables; non-ACPI builds should proceed using defaults without unresolved symbols.

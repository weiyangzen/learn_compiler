# Research: sources/linux/drivers/nvmem/apple-spmi-nvmem.c

## Purpose
This file exposes Apple SPMI-attached PMIC storage/register space as an NVMEM provider with byte-granular read and write access.

## Important APIs/data structures
`apple_spmi_regmap_config` configures 16-bit registers, 8-bit values, and `0xffff` maximum register. Probe creates an `nvmem_config` named `spmi_nvmem`, auto-id, byte stride/word size, size `0xffff`, and uses `regmap_bulk_read`/`regmap_bulk_write` as NVMEM callbacks.

## Control flow
Probe initializes an SPMI extended regmap with `devm_regmap_init_spmi_ext()`, stores it as NVMEM private data, and registers the provider. The NVMEM core subsequently calls the cast regmap bulk helpers for reads and writes.

## Dependencies
The driver depends on SPMI, REGMAP_SPMI, OF matching, and the NVMEM provider API. It is selected through `NVMEM_APPLE_SPMI`.

## Integration points
It binds to `apple,spmi-nvmem` as an `spmi_driver`. It provides a generic cell source for Apple PMIC power and RTC-related settings to NVMEM consumers.

## Risks
The callback casts depend on compatible function signatures between NVMEM reg callbacks and regmap bulk helpers. The provider is writable, so platform descriptions and permissions must avoid exposing unsafe PMIC fields. The configured size is one less than the 16-bit address space count if interpreted as bytes from zero through `0xffff`.

## Test/build signals
Build signals require SPMI and regmap SPMI support. Runtime signals include SPMI probe success, NVMEM registration under `spmi_nvmem*`, byte-granular read/write behavior, and failure propagation from regmap operations.

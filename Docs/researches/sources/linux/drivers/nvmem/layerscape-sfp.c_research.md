# Research: sources/linux/drivers/nvmem/layerscape-sfp.c

## Purpose
This file implements an NVMEM provider for NXP/Freescale Layerscape Security Fuse Processor OTP data.

## Important APIs/data structures
`struct layerscape_sfp_priv` stores the regmap. `struct layerscape_sfp_data` provides OTP size and register endian format per SoC. `layerscape_sfp_read()` bulk-reads 32-bit words from `LAYERSCAPE_SFP_OTP_OFFSET + offset`. The config is named `fsl-sfp` with 4-byte stride and word size.

## Control flow
Probe allocates private data, maps registers, gets match data, creates an MMIO regmap with SoC-specific endian and max register, fills config size/dev/private fields, and registers NVMEM. Reads are delegated to `regmap_bulk_read()`.

## Dependencies
The driver depends on platform/OF matching, MMIO, regmap, property match data, and the NVMEM provider API. Kconfig selects `REGMAP_MMIO`.

## Integration points
It binds to `fsl,ls1021a-sfp` and `fsl,ls1028a-sfp`, exposing the SFP OTP region through NVMEM. Endian differences are handled in regmap config.

## Risks
The read callback assumes 4-byte aligned sizes because it divides byte count by four. Incorrect endian match data would byte-swap fuse values incorrectly. The OTP offset and size must match hardware documents for each compatible.

## Test/build signals
Build signals require `CONFIG_NVMEM_LAYERSCAPE_SFP`. Runtime signals include successful provider registration with size `0x88`, correct big/little endian reads per compatible, and expected unique ID/fuse cell values.

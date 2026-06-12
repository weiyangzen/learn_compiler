# Research: sources/linux/drivers/soc/fsl/guts.c

## Purpose
Registers QorIQ SoC identity by reading the Global Utilities (GUTS/DCFG) System Version Register and optional SFP unique ID.

## Important APIs/Data Structures
`struct fsl_soc_die_attr` maps SVR masks to die names. `struct fsl_soc_data` carries optional SFP compatible/UID offset data. `fsl_guts_of_match` lists many PowerPC and Layerscape compatibles.

## Control Flow
`fsl_guts_init()` finds a matching GUTS/DCFG node, maps it, reads `svr` with endian selection from DT, allocates `soc_device_attribute`, derives machine/family/soc_id/revision, optionally reads an SFP UID, registers the SoC device, and logs the identity.

## Dependencies
Uses OF matching/address mapping, `struct ccsr_guts` from `linux/fsl/guts.h`, SoC bus support, and optional SFP syscon-compatible node lookup.

## Integration Points
Runs as `core_initcall`, making SoC family strings available for `soc_device_match()` users such as DPAA2 DPIO stashing-destination logic.

## Risks
Endian handling depends on the `little-endian` DT property. Unknown SVR values still register family `QorIQ`, which is usable but less specific. Memory allocation failures unwind string allocations manually.

## Test/Build Signals
Boot should log machine, SoC family, SoC ID, and revision. On LS1028A, serial number should be populated when the SFP UID node is present.

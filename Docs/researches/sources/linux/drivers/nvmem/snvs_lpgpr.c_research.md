# Research: sources/linux/drivers/nvmem/snvs_lpgpr.c

## Purpose
Registers the i.MX6/i.MX7 SNVS low-power general-purpose registers as NVMEM with lock-aware writes.

## Important APIs/data structures
`struct snvs_lpgpr_cfg` supplies LPGPR offset, high/low power lock offsets, and size. `snvs_lpgpr_read()` and `snvs_lpgpr_write()` use parent syscon regmap bulk access.

## Control flow
Probe gets match data, finds the parent syscon node, converts it to a regmap, fills 4-byte stride NVMEM config, and registers. Writes first read HPLR and LPLR lock registers and reject if soft or hard lock bits are set, then bulk-write data.

## Dependencies
Uses syscon regmap lookup, OF parent traversal, platform driver matching, and NVMEM provider core.

## Integration points
Supports `fsl,imx6q-snvs-lpgpr`, `fsl,imx6ul-snvs-lpgpr`, and `fsl,imx7d-snvs-lpgpr` with different offsets and sizes.

## Risks
The private struct contains a typo-like `struct device_d *dev` member that is unused here. Write protection is entirely based on lock bits read before the write. Access size is in 32-bit words.

## Test/build signals
Probe failures are missing OF node, parent syscon, match data, or regmap. Write failures return `-EPERM` when locks are set.

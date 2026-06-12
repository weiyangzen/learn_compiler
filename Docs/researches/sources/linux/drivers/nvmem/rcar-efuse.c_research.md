# Research: sources/linux/drivers/nvmem/rcar-efuse.c

## Purpose
Exposes Renesas R-Car E-FUSE/OTP regions as root-only read-only NVMEM while keeping inaccessible portions as keepouts.

## Important APIs/data structures
`struct rcar_fuse_data` selects resource bank and valid offset range. `struct rcar_fuse` stores two keepouts, device, base, and NVMEM handle. `rcar_fuse_reg_read()` wraps `__ioread32_copy()` with runtime PM.

## Control flow
Probe enables runtime PM, maps the matched bank resource, creates keepouts before and after the valid range, sets resource size, and registers NVMEM. Reads resume the device, copy words, then put runtime PM.

## Dependencies
Uses runtime PM, platform resource indexing, OF match data, NVMEM keepouts, and MMIO copy helpers.

## Integration points
Supports multiple R-Car compatibles with different banks/ranges, exposing only the valid eFuse/OTP slice to NVMEM consumers.

## Risks
Incorrect match data could expose wrong bank offsets. The read callback assumes 4-byte-aligned lengths. Runtime PM failures directly fail reads.

## Test/build signals
Probe uses `dev_err_probe()` on NVMEM registration failure; runtime PM errors propagate from reads.

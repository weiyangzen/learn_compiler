# Research: sources/linux/drivers/nvmem/uniphier-efuse.c

## Purpose
Registers Socionext UniPhier eFuse memory as a simple read-only byte-addressable NVMEM provider.

## Important APIs/data structures
`struct uniphier_efuse_priv` holds the MMIO base. `uniphier_reg_read()` copies requested bytes with `readb()`.

## Control flow
Probe maps the resource, fills byte-stride read-only NVMEM config with resource size and legacy fixed cells, and registers.

## Dependencies
Uses platform resource mapping, MMIO byte reads, OF matching, and NVMEM provider registration.

## Integration points
Matches `socionext,uniphier-efuse`; board DT can describe fixed NVMEM cells under the provider.

## Risks
No hardware status or locking is checked. Access policy relies entirely on read-only NVMEM config and resource bounds.

## Test/build signals
Probe failures are allocation, mapping, or NVMEM registration errors; there are no runtime diagnostic messages in reads.

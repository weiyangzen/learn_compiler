# Research: sources/linux/drivers/nvmem/qoriq-efuse.c

## Purpose
Provides a root-only read-only NVMEM view of NXP QorIQ Security Fuse Processor memory.

## Important APIs/data structures
`struct qoriq_efuse_priv` holds the MMIO base. `qoriq_efuse_read()` uses `__ioread32_copy()` for aligned word transfers.

## Control flow
Probe allocates state, maps the only resource, sets size from the resource, and registers a 4-byte stride/word read-only NVMEM provider.

## Dependencies
Uses platform resource mapping, MMIO copy helpers, OF matching, and NVMEM provider APIs.

## Integration points
Matches `fsl,t1023-sfp`; `root_only` limits access to sensitive fuse data.

## Risks
Trailing bytes are ignored by the read callback, relying on NVMEM stride to avoid partial reads. There is no explicit endianness conversion beyond MMIO helper behavior.

## Test/build signals
Successful runtime exposes a root-only NVMEM device named `qoriq_efuse_read`; mapping or registration errors abort probe.

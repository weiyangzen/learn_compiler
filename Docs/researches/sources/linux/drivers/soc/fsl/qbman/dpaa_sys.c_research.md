# Research: sources/linux/drivers/soc/fsl/qbman/dpaa_sys.c

## Purpose
Provides common DPAA helper logic for initializing a device private reserved-memory region used by QBMan blocks.

## Important APIs/Data Structures
`qbman_init_private_mem()` receives a device, memory-region index, expected compatible string, and output DMA address/size pointers.

## Control Flow
The function parses the `memory-region` phandle, verifies the reserved-memory compatible string, retrieves the reserved region, returns its base and size, and releases the node reference. It reports errors for missing or invalid reserved memory.

## Dependencies
Depends on OF reserved memory APIs, DMA address types, and device logging. The header supplies the prototype.

## Integration Points
`bman_ccsr.c` calls this helper to configure FBPR private memory. QMan CCSR support outside this subset likely uses the same helper.

## Risks
The helper returns physical reserved-memory base as a DMA address because reserved memory may not have `struct page` backing. This bypass is intentional but sensitive to IOMMU assumptions.

## Test/Build Signals
On systems with a valid `memory-region`, BMan probe should log allocated private memory and continue. Missing or incompatible reserved memory should fail the caller's probe.

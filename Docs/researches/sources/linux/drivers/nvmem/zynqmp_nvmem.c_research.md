# Research: sources/linux/drivers/nvmem/zynqmp_nvmem.c

## Purpose
Exposes ZynqMP SoC version and eFuse memory through AMD/Xilinx firmware calls as an NVMEM provider with read and write support.

## Important APIs/data structures
`struct xilinx_efuse` is the DMA command block passed to firmware. `zynqmp_efuse_access()` allocates coherent command/data buffers and invokes `zynqmp_pm_efuse_access()`. Public callbacks route SoC version, standard eFuse, and PUF user fuse offsets.

## Control flow
Probe registers a fixed-size byte-stride NVMEM provider. Reads at offset zero call `zynqmp_pm_get_chipid()` and return silicon revision; reads in eFuse/PUF ranges use firmware access; other offsets return `0xDEADBEEF`. Writes are allowed only in eFuse/PUF ranges and enforce PUF row bit restrictions before firmware programming.

## Dependencies
Uses DMA coherent allocation, Xilinx firmware APIs, NVMEM provider core, OF matching, and bit masks.

## Integration points
Matches `xlnx,zynqmp-nvmem-fw`; cells can cover SoC revision and firmware-managed eFuse ranges.

## Risks
All eFuse access depends on firmware enablement and returns `-EOPNOTSUPP` if disabled. Write operations are permanent. PUF fuse bit restrictions are enforced only for known boundary offsets.

## Test/build signals
Runtime logs include unaligned request errors, eFuse disabled, firmware access errors, and chipid debug output.

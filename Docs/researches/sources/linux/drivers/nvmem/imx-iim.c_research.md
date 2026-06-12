# Research: sources/linux/drivers/nvmem/imx-iim.c

## Purpose
This file implements a read-only NVMEM provider for the i.MX IC Identification Module eFuse blocks.

## Important APIs/data structures
`struct imx_iim_drvdata` stores the number of exposed byte registers for each SoC variant. `struct iim_priv` stores MMIO base and clock. `imx_iim_read()` maps byte offsets to IIM bank and register offsets. Probe creates an NVMEM config named `imx-iim` with byte stride and read-only access.

## Control flow
Probe allocates state, maps registers, gets match data, obtains the clock, fills config size from SoC data, and registers NVMEM. Reads enable the clock, loop over requested bytes, compute `bank = i >> 5` and `reg = i & 0x1f`, read one 32-bit register per byte, store the low byte, and disable the clock.

## Dependencies
The driver depends on platform/OF matching, MMIO, clock APIs, and the NVMEM provider API.

## Integration points
It binds to multiple `fsl,imx*-iim` compatibles and exposes SoC eFuse bytes as the `imx-iim` NVMEM provider. Consumers use standard NVMEM APIs or sysfs if enabled.

## Risks
The read loop stores 32-bit reads into `u8` results, so only the low byte is exposed as intended by the IIM layout. Clock enable/disable per read can fail and propagates errors. Correct `nregs` match data is required to avoid overexposing or underexposing fuse banks.

## Test/build signals
Build signals require `CONFIG_NVMEM_IMX_IIM`. Runtime signals include successful clock acquisition, NVMEM registration with expected size per compatible, and valid byte reads from known IIM fuse locations.

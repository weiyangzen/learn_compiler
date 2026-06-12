# Research: sources/linux/drivers/nvmem/imx-ocotp.c

## Purpose
This file implements the memory-mapped i.MX6/i.MX7/i.MX8 OCOTP fusebox NVMEM provider with read and write support, timing programming, shadow reload handling, and fixed OF cell post-processing.

## Important APIs/data structures
`struct ocotp_priv` stores device, clock, base, SoC params, and active config. `struct ocotp_params` defines register count, bank addressing mode, timing function, and control bit masks. `imx_ocotp_nvmem_config` exposes read/write callbacks with 4-byte word size. Match data covers many i.MX6/7/8 variants, including i.MX8MP-specific control bit masks.

## Control flow
Probe maps registers, gets the clock, selects SoC params, fills config size, enables legacy fixed cells and fixup callback, clears stale error state, and registers NVMEM. Reads round to whole words, enable the clock under a global mutex, wait for busy/error clear, read shadow registers, clear read-locked error if `0xBADABADA` appears, copy requested bytes, and disable the clock.

Writes require one aligned word, enable the clock, program timing based on SoC family, wait for idle, compute write address in banked or non-banked mode, write unlock/address, write data registers in the required order, wait for completion, delay for postamble, reload shadow registers, and return bytes written or an error. Fixed DT cells get raw lengths rounded to words and MAC address cells are byte-reversed.

## Dependencies
The driver depends on platform/OF matching, MMIO, clocks, delays, NVMEM provider APIs, and Ethernet constants for MAC handling.

## Integration points
It binds to multiple `fsl,imx*-ocotp` compatibles and exposes the provider as `imx-ocotp`. It integrates with the NVMEM core's fixed-cell parsing and post-processing hooks. Consumers can read calibration, identity, and MAC cells; privileged paths can write OTP words if not read-only by firmware policy.

## Risks
OTP programming is irreversible and timing-sensitive. Wrong timing values, wrong bank addressing, or failing to reload shadows can make fuse values inconsistent. The global config object is mutated at probe time. Some SoC params, such as i.MX7ULP, have no `set_timing` function but writes still call it if writable, so supported write paths must be validated per compatible. Locked reads set hardware error bits that must be cleared before future operations.

## Test/build signals
Build signals require `CONFIG_NVMEM_IMX_OCOTP`. Runtime signals include successful clock and MMIO setup, correct provider size per SoC, valid reads from known shadow registers, proper error clearing for read-locked words, and carefully controlled write tests on disposable OTP words.

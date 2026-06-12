# Research: sources/linux/drivers/nvmem/mxs-ocotp.c

## Purpose
Provides read-only OCOTP access for Freescale i.MX23/i.MX28 MXS SoCs.

## Important APIs/data structures
`struct mxs_ocotp` stores clock, MMIO base, and NVMEM handle. `mxs_ocotp_wait()` polls BUSY and ERROR bits. Match data supplies total size.

## Control flow
Probe maps MMIO, obtains and prepares the clock, registers a cleanup action, sets SoC-specific size, and registers NVMEM. Reads enable the clock, clear error, wait idle, open banks, wait, copy words only from aligned data offsets, close banks, and disable the clock.

## Dependencies
Uses clock framework, STMP set/clear register offsets, MMIO, delays, platform/OF matching, and NVMEM core.

## Integration points
Matches `fsl,imx23-ocotp` and `fsl,imx28-ocotp`. NVMEM stride is 16 while word size is 4, reflecting sparse data layout.

## Risks
Non-data or non-16-byte-aligned offsets are filled with zero, so consumers must align to real data words. Busy or error bits abort the read. Clock is only prepared at probe and enabled per read.

## Test/build signals
Runtime errors return `-EBUSY` or `-EIO`; probe logs failed clock preparation.

# Research: sources/linux/drivers/ssb/sdio.c

## Purpose
Implements SSB transport over SDIO function 1 by managing the backplane address window, register and block accessors, enumeration reads, and CIS-derived invariants.

## Important APIs/Data Structures
`ssb_sdio_ops` provides SSB read/write operations. `ssb_sdio_set_sbaddr_window()` programs `SBADDRLOW/MID/HIGH`. `ssb_sdio_scan_read32()` and `ssb_sdio_scan_switch_coreidx()` serve enumeration. `ssb_sdio_switch_core()` caches the mapped core in `bus->mapped_device`. `ssb_sdio_get_invariants()` parses SDIO tuples into `struct ssb_sprom` and `struct ssb_boardinfo`.

## Control Flow
Enumeration claims the SDIO host, selects the requested core window, reads ID registers, and releases the host. Runtime accessors claim the host, switch core if `bus->sdio_sbaddr` is stale, fold the SSB offset into the selected SDIO window, optionally set the 32-bit access flag, perform SDIO reads/writes or block transfers, log errors, and release the host.

## Dependencies
Depends on Linux MMC/SDIO APIs, SSB register layout and core size constants, Ethernet address sizing, and tuple data made available by the SDIO core. Block I/O is gated by `CONFIG_SSB_BLOCKIO`.

## Integration Points
`scan.c` relies on the scan helpers for SDIO enumeration. Main SSB bus registration uses `ssb_sdio_init()` to initialize the window cache and `ssb_sdio_ops` for normal core access. Wireless drivers consume the SPROM data parsed from SDIO CIS tuples.

## Risks
Tuple validation uses `&&` where `||` would normally express size-field coupling in a few checks; malformed tuples may not be rejected as strictly as intended. Accessors return all-ones defaults on switch/read failure, which can resemble valid erased hardware values. Some devices require `SSB_QUIRK_SDIO_READ_AFTER_WRITE32` for write ordering.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/ssb/sdio.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.

# Research: sources/linux/drivers/mtd/maps/esb2rom.c

## Purpose
`esb2rom.c` maps BIOS flash behind Intel ESB/ESB2 southbridge firmware hub decode windows.

## Important APIs/Data Structures
`struct esb2rom_window` describes the global ROM aperture. `struct esb2rom_map_info` describes each discovered chip. Register constants cover BIOS control, firmware hub decode enables, and window masks from 0.5 MiB through 8 MiB.

## Control Flow
Init manually scans Intel PCI IDs and calls `esb2rom_init_one()`. Probe reads firmware hub decode enables to calculate the ROM window, extends the window downward for lock-register access, checks BIOS write-lock policy, enables BIOS writes, reserves/ioremaps the aperture, then probes 64 KiB steps with CFI and JEDEC. Found chips are resized if necessary, registered as MTDs, and linked for cleanup. Cleanup disables writes, unregisters and destroys all maps, releases resources, unmaps, and drops the PCI device.

## Dependencies
The file depends on PCI config access, top-of-address-space firmware windows, MTD CFI/Jedec probes, list/resource APIs, and map helpers.

## Integration Points
It provides MTD access to BIOS flash through `mtd_device_register()` and `map_info` objects used by chip drivers.

## Risks
The driver enables BIOS writes and explicitly warns through Kconfig context. The source contains an apparent malformed nested comment near the BIOS lock check, so compile validation is important. Incorrect decode interpretation may map the wrong address range.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_ESB2ROM`. Runtime debug output prints device IDs and decode values; failures include closed ROM window, firmware access control, ioremap failure, and no maps found.

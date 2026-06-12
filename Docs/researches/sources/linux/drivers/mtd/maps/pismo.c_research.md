# Research: sources/linux/drivers/mtd/maps/pismo.c

## Purpose
`pismo.c` is an I2C discovery driver for PISMO memory modules. It reads an EEPROM that describes up to five chip-select regions and creates child platform devices for NOR flash or SRAM rather than registering MTD maps directly.

## Important APIs/Data Structures
`struct pismo_cs_block` and `struct pismo_eeprom` model the EEPROM layout, with build-time size assertions. `struct pismo_mem` is the decoded region description. `struct pismo_data` tracks the I2C client, optional VPP callback, and child platform devices.

## Control Flow
Probe verifies I2C functionality, allocates state, reads the 256-byte EEPROM, logs the board name, and iterates chip-select entries. For static NOR entries it creates `physmap-flash` platform devices with `physmap_flash_data`; for static RAM it creates `mtd-ram` devices with `platdata_mtd_ram`. Remove unregisters created children and frees state.

## Dependencies
The file depends on I2C core, platform devices, PISMO platform data, physmap flash platform data, and plat-ram platform data.

## Integration Points
PISMO integrates with MTD indirectly: `physmap-core.c` and `plat-ram.c` bind to the child platform devices created here. Optional VPP is forwarded through `pismo_set_vpp()`.

## Risks
Probe assumes platform data is present when using `pdata->cs_addrs`; missing platform data can crash after EEPROM read. EEPROM checksum is not validated in this file. Memory-controller setup is explicitly left to the platform.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PISMO`. Runtime logs show EEPROM read errors, board name, chip-select descriptions, bad widths, and child-device creation failures.

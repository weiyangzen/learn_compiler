# Research: sources/linux/drivers/nvmem/u-boot-env.c

## Purpose
Provides an MTD-backed NVMEM provider for U-Boot environment partitions and invokes the shared parser to create variable cells.

## Important APIs/data structures
`struct u_boot_env` stores device, NVMEM handle, selected format, and `struct mtd_info`. `u_boot_env_read()` wraps `mtd_read()` for NVMEM access and tolerates bitflip corrections.

## Control flow
Probe allocates state, gets format from OF match data, resolves the MTD device from the node, registers an NVMEM provider sized to the MTD partition, then calls `u_boot_env_parse()` to validate CRC and add cells.

## Dependencies
Depends on MTD, NVMEM provider core, OF matching, platform driver APIs, and the layout parser header.

## Integration points
Supports the same U-Boot environment compatibles as the layout driver, but for MTD-backed environments. The provider and parser together expose variables as NVMEM cells.

## Risks
The MTD reference obtained by `of_get_mtd_device_by_node()` is not explicitly released in this file. Bitflip-corrected reads are accepted, but short reads reject parsing. Parser failures cause probe failure after provider registration attempt.

## Test/build signals
Runtime logs include failed MTD acquisition, failed MTD read, short read, and parser CRC errors from the shared layout code.

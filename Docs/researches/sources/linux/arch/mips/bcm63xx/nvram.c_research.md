# Research: sources/linux/arch/mips/bcm63xx/nvram.c

## Purpose
Parses BCM63xx NVRAM and exposes board-name, MAC-address, and PSI-size helpers to the rest of the platform code.

## Important APIs/Data Structures
- Key functions: `bcm63xx_nvram_init()`, `bcm63xx_nvram_get_mac_address()`, `bcm63xx_nvram_get_psi_size()`
- Data structures/types: `struct bcm963xx_nvram`
- Notable macros/constants: `pr_fmt`, `BCM63XX_DEFAULT_PSI_SIZE`
- Exported symbols: `bcm63xx_nvram_get_name`, `bcm63xx_nvram_get_mac_address`, `bcm63xx_nvram_get_psi_size`

## Control Flow
`bcm63xx_nvram_init()` locates and validates the NVRAM blob. Accessors such as `bcm63xx_nvram_get_mac_address()` and `bcm63xx_nvram_get_psi_size()` then derive values from the cached structure, including sequential MAC allocation.

## Dependencies
- Headers: `<linux/bcm963xx_nvram.h>`, `<linux/init.h>`, `<linux/crc32.h>`, `<linux/export.h>`, `<linux/kernel.h>`, `<linux/if_ether.h>`, `<bcm63xx_nvram.h>`
- Representative call dependencies: `bcm63xx_nvram_init()` -> `memcpy()`, `bcm963xx_nvram_checksum()`, `pr_warn()`, `invalid()`, `BCMCPU_IS_3368()`; `bcm63xx_nvram_get_mac_address()` -> `pr_err()`, `memcpy()`

## Integration Points
Board detection and Ethernet registration depend on these exported helpers.

## Risks
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.

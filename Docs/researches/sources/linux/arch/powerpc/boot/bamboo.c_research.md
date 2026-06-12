# Research: sources/linux/arch/powerpc/boot/bamboo.c

## Purpose
This file provides the shared 44x Bamboo board initializer used by old-U-Boot compatibility wrappers. It sets up the boot-wrapper runtime and registers Bamboo-specific device-tree fixups.

## Important APIs / Data Structures
The important functions are `bamboo_fixups()` and `bamboo_init()`. Two static MAC-address pointers, `bamboo_mac0` and `bamboo_mac1`, preserve firmware data for later device-tree patching. The code uses shared helpers from `4xx.c` such as `ibm440ep_fixup_clocks()`, `ibm4xx_sdram_fixup_memsize()`, and `ibm4xx_quiesce_eth()`.

## Control Flow
`bamboo_init()` stores MAC-address pointers, sets `platform_ops.fixups` and `platform_ops.exit`, initializes the embedded FDT, and brings up the serial console. Later, the boot-wrapper runtime invokes `bamboo_fixups()`, which patches clocks, memory size, Ethernet reset state, and MAC-address aliases.

## Dependencies
It depends on boot-wrapper runtime headers, DCR and 4xx helper code, `platform_ops`, `_dtb_start`, and serial/FDT initialization helpers.

## Integration Points
`cuboot-bamboo.c` delegates to this file after unpacking old U-Boot board data. The shared init also mirrors the same general pattern used by other 44x board wrappers in this subset.

## Risks
The clock constants are board-specific literals, so firmware or hardware variants with different oscillators would be described incorrectly. Ethernet quiesce is also hard-coded to specific MMIO addresses.

## Test / Build Signals
Compilation under `CONFIG_44x` is the build signal. Runtime signals include correct serial output, correct memory sizing, valid MAC addresses in the final FDT, and reliable reboot via `ibm44x_dbcr_reset`.

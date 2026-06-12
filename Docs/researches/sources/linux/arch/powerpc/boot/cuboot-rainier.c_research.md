# Research: sources/linux/arch/powerpc/boot/cuboot-rainier.c

## Purpose
This wrapper provides old-U-Boot compatibility for Rainier boards and applies Rainier-specific 44x device-tree fixups.

## Important APIs / Data Structures
The main logic lives in `rainier_fixups()`, which calls `ibm440ep_fixup_clocks()`, `ibm4xx_fixup_ebc_ranges()`, `ibm4xx_denali_fixup_memsize()`, and MAC-alias fixups for `ethernet0` and `ethernet1`. `bd_t bd` holds the copied board info.

## Control Flow
`platform_init()` runs generic cuboot setup, installs `rainier_fixups()` and `ibm44x_dbcr_reset`, initializes the embedded FDT, and starts the serial console. Later, the fixup callback patches clocks, localbus ranges, DRAM size, and MAC aliases.

## Dependencies
It depends on the shared 4xx/44x helper layer, generic cuboot support, and boot-wrapper runtime services.

## Integration Points
The file is one of several 44x board wrappers selected by the boot Makefile. Its memory sizing specifically relies on the Denali helper’s model-based special handling for Rainier.

## Risks
Clock values are hard-coded, and correct Denali handling depends on model strings and hardware register interpretation. If firmware data or oscillator values differ, the wrapper will describe the board incorrectly.

## Test / Build Signals
Build signal is successful `cuImage.rainier` generation. Runtime signals include correct DRAM size, EBC mappings, serial operation, and reboot behavior.

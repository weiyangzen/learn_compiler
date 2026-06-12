# Research: sources/linux/arch/powerpc/boot/cuboot-taishan.c

## Purpose
This wrapper adapts old-U-Boot state for Taishan and applies 440GX-style shared fixups for clocks, memory, Ethernet aliases, and EBC mappings.

## Important APIs / Data Structures
It uses `BSS_STACK(4096)` for wrapper stack reservation, stores firmware data in `bd_t bd`, and defines `taishan_fixups()` around `ibm440gx_fixup_clocks()`, `ibm4xx_sdram_fixup_memsize()`, `dt_fixup_mac_address_by_alias()`, and `ibm4xx_fixup_ebc_ranges()`.

## Control Flow
`platform_init()` performs cuboot bootstrap, installs the fixup callback, initializes the FDT, and enables serial output. During fixup, the wrapper uses a hard-coded `sysclk`, derives bus clocks, patches memory, MAC aliases, and the EBC ranges node.

## Dependencies
It depends on the generic cuboot layer, 4xx helper code, and target-specific board-info definitions.

## Integration Points
This file is one of the 44x-family wrappers in the boot Makefile and is distinguished by selecting `TARGET_440GX`.

## Risks
A FIXME notes that `sysclk` should be derived from FPGA registers rather than hard-coded, so clock correctness is a known weak point. That can affect every downstream peripheral clock property in the DT.

## Test / Build Signals
Build signal is successful `cuImage.taishan` generation. Runtime signals include correct bus clocks, RAM sizing, and device-tree range information for local peripherals.

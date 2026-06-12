# Research: sources/linux/arch/powerpc/boot/cuboot-warp.c

## Purpose
This wrapper adds old-U-Boot compatibility for Warp boards and applies a compact 44x fixup sequence.

## Important APIs / Data Structures
`warp_fixups()` calls `ibm440ep_fixup_clocks()`, `ibm4xx_sdram_fixup_memsize()`, `ibm4xx_fixup_ebc_ranges()`, and a single `ethernet0` alias patch. `bd_t bd` holds firmware board data.

## Control Flow
`platform_init()` bootstraps the generic cuboot environment, installs the fixup and reset callbacks, initializes the FDT, and starts the serial console. The fixup callback later patches board clocks, RAM size, EBC ranges, and the Ethernet MAC alias.

## Dependencies
It depends on the generic cuboot layer, the shared 4xx helper implementation, and wrapper runtime services.

## Integration Points
The file is selected as `cuImage.warp` and follows the same wrapper pattern as other 44x boards, with fewer MACs and a simpler fixup set.

## Risks
Clock inputs are hard-coded, and only one Ethernet alias is repaired. If the DTS or firmware expects more extensive updates, this wrapper will not provide them.

## Test / Build Signals
Build signal is successful wrapper image generation. Runtime signals include serial stability, correct memory size, and a valid `ethernet0` MAC in the final FDT.

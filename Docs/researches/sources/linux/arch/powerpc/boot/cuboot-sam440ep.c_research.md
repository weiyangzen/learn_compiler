# Research: sources/linux/arch/powerpc/boot/cuboot-sam440ep.c

## Purpose
This wrapper adapts old-U-Boot data for Sam440ep systems and applies a Bamboo-like but board-tuned 44x fixup sequence.

## Important APIs / Data Structures
`sam440ep_fixups()` is the key function. It uses fixed clock constants, `ibm440ep_fixup_clocks()`, `ibm4xx_sdram_fixup_memsize()`, `ibm4xx_quiesce_eth()`, and `dt_fixup_mac_addresses()`. `bd_t bd` carries the incoming firmware state.

## Control Flow
After generic cuboot initialization, `platform_init()` registers the fixup callback and reset hook, then initializes FDT and console. The later fixup path adjusts clocks and memory, forces the Ethernet blocks into reset, and patches both MAC addresses.

## Dependencies
It depends on the shared 4xx helper implementation, the generic cuboot layer, and board-info fields in `ppcboot.h`.

## Integration Points
The file is selected as a board-specific `cuImage.sam440ep` wrapper and shares a large portion of its flow with the Bamboo/Yosemite family.

## Risks
The hard-coded oscillator values and MMIO Ethernet addresses are board assumptions. Any Sam440ep firmware variation that breaks those assumptions will yield wrong clocking or device state.

## Test / Build Signals
Build signal is successful wrapper compilation and image generation. Runtime signals include correct serial console timing, valid RAM size, and proper Ethernet MAC fixup.

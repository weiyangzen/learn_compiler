# Research: sources/linux/arch/powerpc/boot/cuboot-katmai.c

## Purpose
This wrapper adapts old-U-Boot data for Katmai boards and applies 440SPe-specific clock, memory, MAC, and EBC-range fixups.

## Important APIs / Data Structures
`bd_t bd` stores board info, `BSS_STACK(4096)` reserves wrapper stack space, and `katmai_fixups()` calls `ibm440spe_fixup_clocks()`, `ibm440spe_fixup_memsize()`, `dt_fixup_mac_address()`, and `ibm4xx_fixup_ebc_ranges()`.

## Control Flow
`platform_init()` performs generic cuboot setup, assigns `platform_ops.fixups`, initializes the FDT, and starts serial output. The later fixup callback injects board-specific oscillator constants, repairs memory size from hardware registers, patches the single Ethernet MAC, and updates the localbus ranges.

## Dependencies
It depends on `4xx.c` helpers, DCR/register definitions, generic cuboot support, and the bundled DTB.

## Integration Points
The wrapper is selected for Katmai image builds and is one of the 44x family members that consume shared 4xx helper logic with different constant inputs.

## Risks
The comment explicitly notes reused 440GX clock logic for 440SP code paths, which is a compatibility assumption rather than a dedicated implementation. Fixed clock literals are another sensitivity point.

## Test / Build Signals
Build signal is successful Katmai wrapper image generation. Runtime signals include correct RAM sizing, valid EBC ranges, and working console/network initialization under the kernel.

# Research: sources/linux/arch/powerpc/boot/cuboot-sequoia.c

## Purpose
This file handles old-U-Boot compatibility for Sequoia boards, using the shared 44x helper layer to repair clocks, memory, EBC ranges, and Ethernet aliases.

## Important APIs / Data Structures
Its main hook is `sequoia_fixups()`, which combines `ibm440ep_fixup_clocks()`, `ibm4xx_fixup_ebc_ranges()`, `ibm4xx_denali_fixup_memsize()`, and MAC alias updates. `platform_init()` also sets `platform_ops.exit` to `ibm44x_dbcr_reset`.

## Control Flow
Common cuboot startup copies board data and initializes generic wrapper state. The registered fixup callback later patches the embedded DT with board-specific clock and memory information before kernel handoff.

## Dependencies
It depends on the same 4xx/44x boot infrastructure used by Rainier and other 44x boards, plus the cuboot board-info shim.

## Integration Points
The file is selected by `CONFIG_SEQUOIA` image rules and is closely tied to the Denali memory helper’s board-model special case.

## Risks
As with Rainier, the correctness of DRAM sizing and clock reporting depends on specific oscillator and controller assumptions. A stale DTS path for `/plb/opb/ebc` would also break range repair.

## Test / Build Signals
Build signal is generation of `cuImage.sequoia`. Runtime signals include accurate RAM size, proper MAC aliases, and stable early boot on Sequoia hardware.

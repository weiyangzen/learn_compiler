# Research: sources/linux/arch/powerpc/boot/cuboot-83xx.c

## Purpose
This board wrapper adapts older U-Boot handoff data for 83xx systems and repairs the boot-wrapper device tree with 83xx-specific memory, clock, and Ethernet alias information.

## Important APIs / Data Structures
`platform_fixups()` is the substantive logic, using `bd_t bd` fields such as `bi_memstart`, `bi_memsize`, `bi_intfreq`, `bi_busfreq`, `bi_enetaddr`, and `bi_enet1addr`.

## Control Flow
After common cuboot initialization, the wrapper registers `platform_fixups()`. That fixup patches RAM, MAC aliases `ethernet0` and `ethernet1`, CPU clocks, then locates the SOC node and updates its bus frequency and the frequency of serial child nodes.

## Dependencies
It depends on boot-wrapper device-tree helpers, `cuboot.h`, and target-specific board-info layout from `ppcboot.h`.

## Integration Points
It is selected by the boot Makefile under `CONFIG_PPC_83xx` and is used when generating old-U-Boot style `cuImage` targets for those boards.

## Risks
As with related wrappers, the code relies on DTS structure conventions rather than exact node paths. If serial nodes move or alias naming differs, fixups may be incomplete.

## Test / Build Signals
Build signal is successful wrapper compilation and `cuImage.mpc832x_rdb` / `cuImage.mpc8349...` generation. Runtime signals are correct serial clocks and Ethernet MAC aliases.

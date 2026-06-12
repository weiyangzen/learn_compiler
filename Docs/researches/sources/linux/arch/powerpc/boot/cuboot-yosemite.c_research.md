# Research: sources/linux/arch/powerpc/boot/cuboot-yosemite.c

## Purpose
This wrapper adapts old-U-Boot state for Yosemite boards and applies a 44x fixup path similar to Sam440ep/Bamboo but with Yosemite-specific clock constants.

## Important APIs / Data Structures
The main work is in `yosemite_fixups()`, which invokes `ibm440ep_fixup_clocks()`, `ibm4xx_sdram_fixup_memsize()`, `ibm4xx_quiesce_eth()`, and MAC alias updates for two interfaces. `platform_init()` also installs `ibm44x_dbcr_reset` as the exit hook.

## Control Flow
During startup, the file copies U-Boot board data, registers fixups, initializes the DTB, and enables serial output. Later, the fixup callback patches clock properties, RAM size, Ethernet reset state, and MAC aliases before the kernel takes over.

## Dependencies
It depends on cuboot bootstrap helpers and the shared 4xx/44x fixup implementation.

## Integration Points
The wrapper Makefile selects it for `cuImage.yosemite`. It belongs to the same family of board wrappers that combine old-U-Boot conversion with shared 44x helper code.

## Risks
As with similar wrappers, wrong oscillator constants or MMIO reset addresses would produce an inaccurate device tree or leave hardware in an unexpected state.

## Test / Build Signals
Build signal is successful image generation. Runtime signals are correct early serial behavior, valid MAC aliases, and matching RAM size in the booted kernel.

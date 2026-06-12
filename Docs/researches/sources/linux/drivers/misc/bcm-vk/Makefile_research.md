# Research: sources/linux/drivers/misc/bcm-vk/Makefile

## Purpose
Builds the Broadcom VK driver as a composite object with optional tty support.

## Important APIs/Data Structures
`obj-$(CONFIG_BCM_VK)` builds `bcm_vk.o`. Mandatory object files are `bcm_vk_dev.o`, `bcm_vk_msg.o`, and `bcm_vk_sg.o`. `bcm_vk-$(CONFIG_BCM_VK_TTY)` conditionally adds `bcm_vk_tty.o`.

## Control Flow
No runtime flow exists. Build-time conditionals determine whether tty-specific functions are linked or replaced by inline stubs from `bcm_vk.h`.

## Dependencies
Depends on `CONFIG_BCM_VK` and optional `CONFIG_BCM_VK_TTY`.

## Integration Points
Links PCI/device lifecycle, message queue handling, scatter-gather support, and optional tty implementation into one module.

## Risks
Because `bcm_vk_dev.c` calls symbols implemented in other objects, object list drift causes link failures. TTY-disabled builds rely on header stubs for all tty references.

## Test/Build Signals
Build should cover `BCM_VK_TTY=y` and disabled cases. Link output should have no unresolved `bcm_vk_msg_*`, scatter-gather, or tty symbols.

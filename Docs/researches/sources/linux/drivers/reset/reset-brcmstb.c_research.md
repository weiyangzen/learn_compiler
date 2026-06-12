# Research: sources/linux/drivers/reset/reset-brcmstb.c

## Purpose
This file implements the Broadcom STB SUN_TOP_CTRL_SW_INIT style reset controller.

## Important APIs/data structures
`struct brcmstb_reset` stores the base address and `reset_controller_dev`. Macros compute bank and bit from reset ID and define set, clear, and status offsets per bank.

## Control flow
Probe maps the resource, computes the number of resets from resource size and bank layout, and registers the controller using default one-cell translation. Assert writes the set register, deassert writes the clear register, and status reads the status register for the selected bank.

## Dependencies
The driver depends on platform bus, OF matching, MMIO access, and reset-controller APIs.

## Integration points
The OF compatible is `brcm,brcmstb-reset`. Kconfig covers Broadcom STB and BCM2835 platforms.

## Risks
Reset count is derived from MMIO resource size. An incorrect device-tree resource length can expose too few or too many reset IDs.

## Test/build signals
Built by `CONFIG_RESET_BRCMSTB`. Probe success requires one correctly sized MMIO resource.

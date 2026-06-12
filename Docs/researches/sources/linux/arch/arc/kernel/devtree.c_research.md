# Research: sources/linux/arch/arc/kernel/devtree.c

## Purpose
Handles early ARC machine selection from the flattened device tree and derives the early serial base baud.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
It scans the passed DTB, iterates registered `machine_desc` records, selects a matching machine, and derives `arc_base_baud` from compatible strings when earlycon support is enabled.

## Dependencies
- Includes: <linux/init.h>, <linux/reboot.h>, <linux/memblock.h>, <linux/of.h>, <linux/of_fdt.h>, <asm/mach_desc.h>, <asm/serial.h>

## Integration Points
Called from ARC boot setup before normal platform initialization. It ties the embedded or U-Boot-provided DTB to `machine_desc` dispatch and early serial configuration.

## Risks
A mismatched or invalid DTB leaves the kernel without a machine descriptor and can halt boot early. The baud-rate table is also board-specific and intentionally narrow.

## Test/Build Signals
Exercised on every DT boot; failures surface during very early bring-up, often before full console availability.

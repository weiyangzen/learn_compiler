# Research: sources/linux/arch/powerpc/boot/cuboot-824x.c

## Purpose
This file provides old-U-Boot compatibility for MPC824x platforms by translating firmware board info into boot-wrapper device-tree fixups.

## Important APIs / Data Structures
`bd_t bd` stores the copied board descriptor. `platform_fixups()` patches memory, Ethernet MACs, CPU clocks, and the bus/serial clock-frequency properties under the SOC node.

## Control Flow
`platform_init()` performs the common cuboot bootstrap, then assigns `platform_fixups()`. The fixup function updates memory and clocks, locates the SOC node, stamps its `bus-frequency`, and iterates child serial nodes to set each local `clock-frequency`.

## Dependencies
It depends on `cuboot.h`, `ppcboot.h`, and boot-wrapper device-tree traversal helpers like `find_node_by_devtype()` and `get_parent()`.

## Integration Points
The wrapper Makefile builds this file for 82xx/824x image targets. It participates in the same old-U-Boot compatibility pipeline as the other `cuboot-*` files.

## Risks
It assumes serial nodes that need clock patching are direct children of the SOC node. Divergent DTS structures or incomplete board-info fields could leave device-tree clocks inconsistent with hardware.

## Test / Build Signals
The main build signal is successful generation of `cuboot-824x.o` for relevant image targets. Runtime validation is proper serial operation and accurate frequency values after boot-wrapper fixup.

# Research: sources/linux/arch/powerpc/boot/cuboot-pq2.c

## Purpose
This file is the most involved old-U-Boot compatibility wrapper in the subset. It adapts PowerQUICC II/82xx firmware data and actively reprograms localbus and PCI hardware to match the bundled device tree.

## Important APIs / Data Structures
Important structures are `struct cs_range`, `struct pci_range`, and the staging buffers `cs_ranges_buf` and `pci_ranges_buf`. Core functions are `update_cs_ranges()`, `fixup_pci()`, `pq2_platform_fixups()`, and `platform_init()`. The file also relies on `fsl_get_immr()` and direct MMIO/DCR helpers.

## Control Flow
After generic cuboot bootstrap, `pq2_platform_fixups()` patches memory, MACs, CPU clocks, and CPM/BRG clock properties. It then calls `update_cs_ranges()` to rewrite localbus BRx/ORx register pairs from DT `ranges`, and `fixup_pci()` to validate PCI DT shape, derive inbound/outbound windows, program host bridge translation registers, optionally deassert reset, and enable bus-master/memory access.

## Dependencies
It depends on `cuboot.h`, `io.h`, `fsl-soc.h`, device-tree helpers, and old-U-Boot board-info fields from `ppcboot.h`.

## Integration Points
The wrapper Makefile selects this file for PQ2/82xx targets. It also complements kernel-side expectations that the final DT and actual bridge programming agree before the kernel starts using localbus and PCI devices.

## Risks
This file encodes many structural assumptions about DT `ranges`, parent address-cell sizes, controller register spacing, contiguous memory windows, and bridge reset timing. On unsupported layouts it falls back to existing firmware setup, which is safer but may still leave stale configuration in place.

## Test / Build Signals
Build signal is successful generation of PQ2 wrapper images. Runtime signals include functioning PCI enumeration, correct localbus mappings, valid CPM clocks, and no early bridge hangs after wrapper execution.

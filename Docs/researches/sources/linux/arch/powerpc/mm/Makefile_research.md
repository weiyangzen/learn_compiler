# Research: sources/linux/arch/powerpc/mm/Makefile

## Purpose
Top-level Kbuild file for the PowerPC memory-management implementation. It selects the common MM objects and then pulls in architecture-family subdirectories such as nohash, Book3S 32-bit, and Book3S 64-bit.

## Important APIs/Data Structures
Important build variables are the base `obj-y` list and the conditional `obj-$(CONFIG_...)` additions for `nohash/`, `book3s32/`, `book3s64/`, NUMA, hugetlb, non-coherent DMA, copro faults, PTDUMP, and KASAN support.

## Control Flow
Kbuild first defines the always-built MM core for PowerPC, then conditionally descends into implementation-specific subdirectories according to MMU and platform configuration. The listed subdirectory Makefiles provide the next level of specialization.

## Dependencies
Depends on many Kconfig symbols, especially `CONFIG_PPC_MMU_NOHASH`, `CONFIG_PPC_BOOK3S_32`, and `CONFIG_PPC_BOOK3S_64`.

## Integration Points
This file is the integration point that makes the listed Book3S MMU sources reachable at all. Its choices determine whether hash-table code, radix code, or nohash code enter the build.

## Risks
Build-graph drift is the main risk: moving code between subdirectories without updating this file can silently drop whole MMU implementations from selected configurations.

## Test/Build Signals
The object lists themselves are the build signal. There are no tests defined here, but boot viability on the selected MMU family depends on this file being correct.

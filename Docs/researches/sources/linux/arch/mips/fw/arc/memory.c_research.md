# Research: sources/linux/arch/mips/fw/arc/memory.c

## Purpose
memory.c: PROM library functions for acquiring/using memory descriptors

## Important APIs/Data Structures
Functions/macros: ArcGetMemoryDescriptor, memtype_classify_arcs, memtype_classify_arc, prom_memtype_classify, prom_meminit, prom_cleanup.
Key structs/enums/typedefs: linux_mdesc.
Important macros/constants: MAX_PROM_MEM, ARC_PAGE_SHIFT, mtypes.

## Control Flow
Main entry points in this file are ArcGetMemoryDescriptor, memtype_classify_arcs, memtype_classify_arc, prom_memtype_classify, prom_meminit, prom_cleanup.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/init.h, linux/kernel.h, linux/types.h, linux/sched.h, linux/mm.h, linux/memblock.h, linux/swap.h, asm/sgialib.h, asm/page.h, asm/bootinfo.h.
Firmware interaction depends on ARC call macros from `asm/sgialib.h` and the PROM vector setup performed by ARC init code.
Memory setup depends on early-boot memblock APIs to publish or reserve physical regions before the page allocator takes over.

## Integration Points
This file integrates with the ARC PROM path used on legacy SGI/Jazz/SNI systems through globals such as `prom_flags`, `arcs_cmdline`, `romvec`, and firmware descriptor types.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.
Incorrect memory classification here would corrupt ownership boundaries between firmware-reserved memory and kernel-managed RAM.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.

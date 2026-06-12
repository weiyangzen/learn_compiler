# Research: sources/linux/arch/mips/fw/sni/sniprom.c

## Purpose
Big Endian PROM code for SNI RM machines

## Important APIs/Data Structures
Functions/macros: prom_putchar, sni_mem_init, prom_init.
Key structs/enums/typedefs: membank.
Important macros/constants: PROM_GET_MEMCONF, PROM_GET_HWCONF, PROM_VEC, PROM_ENTRY, ___prom_putchar, ___prom_getenv, ___prom_get_memconf, ___prom_get_hwconf, O32_STK, __PROM_O32, _prom_putchar, _prom_getenv.

## Control Flow
Main entry points in this file are prom_putchar, sni_mem_init, prom_init.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/kernel.h, linux/init.h, linux/memblock.h, linux/string.h, linux/console.h, asm/addrspace.h, asm/sni.h, asm/mipsprom.h, asm/mipsregs.h, asm/bootinfo.h, asm/setup.h.
Memory setup depends on early-boot memblock APIs to publish or reserve physical regions before the page allocator takes over.

## Integration Points
This file integrates the SNI PROM boot path with generic MIPS bootinfo, early console, and memblock setup.

## Risks
String and buffer handling is early-boot and lightly abstracted, so incorrect firmware-provided lengths or assumptions could truncate, overrun, or silently mis-shape boot parameters.
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.

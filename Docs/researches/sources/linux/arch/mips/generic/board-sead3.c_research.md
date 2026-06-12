# Research: sources/linux/arch/mips/generic/board-sead3.c

## Purpose
Author: Paul Burton <paul.burton@mips.com>

## Important APIs/Data Structures
Functions/macros: sead3_detect, append_memory, remove_gic, sead3_measure_hpt_freq.
Key structs/enums/typedefs: yamon_mem_region, mips_fdt_fixup.
Important macros/constants: pr_fmt, SEAD_CONFIG, SEAD_CONFIG_GIC_PRESENT, MIPS_REVISION, MIPS_REVISION_MACHINE, MIPS_REVISION_MACHINE_SEAD3.

## Control Flow
Main entry points in this file are sead3_detect, append_memory, remove_gic, sead3_measure_hpt_freq.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/errno.h, linux/libfdt.h, linux/printk.h, linux/sizes.h, asm/fw/fw.h, asm/io.h, asm/machine.h, asm/yamon-dt.h.
Device-tree manipulation relies on libfdt or OF helpers to validate, mutate, and consume FDT blobs.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.

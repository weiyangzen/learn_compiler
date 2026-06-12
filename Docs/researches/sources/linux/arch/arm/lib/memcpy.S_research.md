# Research: sources/linux/arch/arm/lib/memcpy.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include __memcpy, mmiocpy, memcpy.

## Control Flow
- Execution is a short register-level sequence specialized for this helper, often with separate fast paths for alignment, carry handling, endian handling, or architecture revision.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, asm/assembler.h, asm/unwind.h, copy_template.S.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- These routines are performance-critical and fault-sensitive; off-by-one or alignment mistakes can silently corrupt memory or user copies across the whole architecture.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols __memcpy, mmiocpy, memcpy.
- Successful assembly and linkage into the ARM support library are the main build signals for this file.

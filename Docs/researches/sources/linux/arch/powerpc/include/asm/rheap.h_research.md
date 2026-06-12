# Research: sources/linux/arch/powerpc/include/asm/rheap.h

## Purpose
Region-heap allocator interface used to manage aligned address ranges and ownership tags over arbitrary physical or virtual regions. The header comment frames it as include/asm-ppc/rheap.h Header file for the implementation of a remote heap 2004 (c) INTRACOM S.A. Greece. This file is licensed under.

## Important APIs/Data Structures
Key callable entry points include `rh_destroy`, `rh_init`, `rh_attach_region`, `rh_detach_region`, `rh_alloc_align`, `rh_alloc`, `rh_alloc_fixed`, `rh_free`. Important data structures or enums include `_rh_block`, `list_head`, `_rh_info`, `_rh_stats`. Important compile-time constants/macros include `__ASM_PPC_RHEAP_H__`, `RHIF_STATIC_INFO`, `RHIF_STATIC_BLOCK`, `RHGS_FREE`, `RHGS_TAKEN`. Its direct include surface ties it to `linux/list.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `rh_destroy`, `rh_init`, `rh_attach_region`, `rh_detach_region`, `rh_alloc_align`, `rh_alloc`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `linux/list.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `rh_destroy`, `rh_init`, `rh_attach_region`, `rh_detach_region`, `rh_alloc_align`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `rh_destroy`, `rh_init`, `rh_attach_region`, `rh_detach_region`.

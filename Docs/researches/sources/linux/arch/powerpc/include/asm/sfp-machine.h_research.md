# Research: sources/linux/arch/powerpc/include/asm/sfp-machine.h

## Purpose
PowerPC soft-float backend tuning header that teaches the generic soft-fp code how to multiply, divide, round, and encode NaNs on this architecture. The header comment frames it as Machine-dependent software floating-point definitions.  PPC version This file is part of the GNU C Library The GNU C Library is free software; you can redistribute it and/or.

## Important APIs/Data Structures
Key callable entry points include `_FP_PACK_CANONICAL`, `FP_DECL_S`, `FP_CONV`, `_FP_UNPACK_CANONICAL`, `__asm__`. Important compile-time constants/macros include `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`, `__ll_B`, `__ll_lowpart`, `__ll_highpart`, `_FP_MUL_MEAT_S`. Its direct include surface ties it to `linux/kernel.h`, `linux/sched.h`, `linux/types.h`, `asm/byteorder.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `_FP_PACK_CANONICAL`, `FP_DECL_S`, `FP_CONV`, `_FP_UNPACK_CANONICAL`, `__asm__`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `linux/kernel.h`, `linux/sched.h`, `linux/types.h`, `asm/byteorder.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `_FP_PACK_CANONICAL`, `FP_DECL_S`, `FP_CONV`, `_FP_UNPACK_CANONICAL`, `__asm__`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `_FP_PACK_CANONICAL`, `FP_DECL_S`, `FP_CONV`, `_FP_UNPACK_CANONICAL`.

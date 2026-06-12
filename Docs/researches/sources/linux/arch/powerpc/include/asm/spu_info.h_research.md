# Research: sources/linux/arch/powerpc/include/asm/spu_info.h

## Purpose
Thin bridge that combines SPU kernel declarations with the exported UAPI SPU information structures. The header comment frames it as SPU info structures.

## Important APIs/Data Structures
Important compile-time constants/macros include `_SPU_INFO_H`. Its direct include surface ties it to `asm/spu.h`, `uapi/asm/spu_info.h`. The critical state is the SPU object layout, mailbox/MFC command encodings, and any save-area or priv1 callback table that other SPU management code dereferences directly.

## Control Flow
SPU runtime paths consume these declarations in a predictable sequence: allocate or locate an `spu`, prepare mailbox/MFC or context-save state, call low-level helpers such as the declared SPU operations, and then hand control back to the scheduler, fault handler, or SPU filesystem code.

## Dependencies
Direct include dependencies are `asm/spu.h`, `uapi/asm/spu_info.h`. SPU headers depend on Cell-specific register definitions, scheduler/workqueue infrastructure, and MM/device types that own SPU lifetimes outside this file.

## Integration Points
These declarations integrate with Cell SPU scheduling, context-switching, SPUFS exposure, interrupt handling, and low-level mailbox/MFC fault logic that expects the shared SPU layouts and callbacks defined here.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. For SPU paths, layout drift in context-save structures, mailbox command encodings, or callback tables can corrupt SPU state, break scheduling, or cause hard-to-debug Cell-specific faults.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include successful SPU context save/restore, mailbox/DMA operations, SPUFS-visible state, and clean compilation of the Cell-specific SPU management code. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.

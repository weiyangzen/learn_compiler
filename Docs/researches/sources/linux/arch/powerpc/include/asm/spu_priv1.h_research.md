# Research: sources/linux/arch/powerpc/include/asm/spu_priv1.h

## Purpose
Priv1 operations table for low-level SPU interrupt, affinity, and MFC fault register management. The header comment frames it as Defines an spu hypervisor abstraction layer access to priv1 registers.

## Important APIs/Data Structures
Key callable entry points include `void`, `u64`, `spu_int_mask_and`, `spu_int_mask_or`, `spu_int_mask_set`, `spu_int_mask_get`, `spu_int_stat_clear`, `spu_int_stat_get`. Important data structures or enums include `spu`, `spu_context`, `spu_priv1_ops`, `spu_management_ops`. Important compile-time constants/macros include `_SPU_PRIV1_H`. Its direct include surface ties it to `linux/types.h`. The critical state is the SPU object layout, mailbox/MFC command encodings, and any save-area or priv1 callback table that other SPU management code dereferences directly.

## Control Flow
SPU runtime paths consume these declarations in a predictable sequence: allocate or locate an `spu`, prepare mailbox/MFC or context-save state, call low-level helpers such as `void`, `u64`, `spu_int_mask_and`, `spu_int_mask_or`, `spu_int_mask_set`, `spu_int_mask_get`, and then hand control back to the scheduler, fault handler, or SPU filesystem code.

## Dependencies
Direct include dependencies are `linux/types.h`. SPU headers depend on Cell-specific register definitions, scheduler/workqueue infrastructure, and MM/device types that own SPU lifetimes outside this file.

## Integration Points
These declarations integrate with Cell SPU scheduling, context-switching, SPUFS exposure, interrupt handling, and low-level mailbox/MFC fault logic that expects the shared SPU layouts and callbacks defined here.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. For SPU paths, layout drift in context-save structures, mailbox command encodings, or callback tables can corrupt SPU state, break scheduling, or cause hard-to-debug Cell-specific faults.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include successful SPU context save/restore, mailbox/DMA operations, SPUFS-visible state, and clean compilation of the Cell-specific SPU management code. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `void`, `u64`, `spu_int_mask_and`, `spu_int_mask_or`.

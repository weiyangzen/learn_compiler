# Research: sources/linux/arch/powerpc/include/asm/spu.h

## Purpose
Main SPU management header for Cell systems, defining SPU objects, queues, mailboxes, DMA command codes, and scheduler-visible state. The header comment frames it as SPU core / file system interface and HW structures.

## Important APIs/Data Structures
Key callable entry points include `void`, `spu_init_channels`, `spu_irq_setaffinity`, `spu_setup_kernel_slbs`, `spu_invalidate_slbs`, `spu_associate_mm`, `spu_64k_pages_available`, `spu_flush_all_slbs`. Important data structures or enums include `spu_context`, `spu_runqueue`, `spu_lscsa`, `device_node`, `spu`, `spu_problem`, `spu_priv2`, `list_head`. Important compile-time constants/macros include `_SPU_H`, `LS_SIZE`, `LS_ADDR_MASK`, `MFC_PUT_CMD`, `MFC_PUTS_CMD`, `MFC_PUTR_CMD`, `MFC_PUTF_CMD`, `MFC_PUTB_CMD`. Its direct include surface ties it to `linux/workqueue.h`, `linux/device.h`, `linux/mutex.h`, `asm/reg.h`, `asm/copro.h`. The critical state is the SPU object layout, mailbox/MFC command encodings, and any save-area or priv1 callback table that other SPU management code dereferences directly.

## Control Flow
SPU runtime paths consume these declarations in a predictable sequence: allocate or locate an `spu`, prepare mailbox/MFC or context-save state, call low-level helpers such as `void`, `spu_init_channels`, `spu_irq_setaffinity`, `spu_setup_kernel_slbs`, `spu_invalidate_slbs`, `spu_associate_mm`, and then hand control back to the scheduler, fault handler, or SPU filesystem code.

## Dependencies
Direct include dependencies are `linux/workqueue.h`, `linux/device.h`, `linux/mutex.h`, `asm/reg.h`, `asm/copro.h`. SPU headers depend on Cell-specific register definitions, scheduler/workqueue infrastructure, and MM/device types that own SPU lifetimes outside this file.

## Integration Points
These declarations integrate with Cell SPU scheduling, context-switching, SPUFS exposure, interrupt handling, and low-level mailbox/MFC fault logic that expects the shared SPU layouts and callbacks defined here.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. For SPU paths, layout drift in context-save structures, mailbox command encodings, or callback tables can corrupt SPU state, break scheduling, or cause hard-to-debug Cell-specific faults.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include successful SPU context save/restore, mailbox/DMA operations, SPUFS-visible state, and clean compilation of the Cell-specific SPU management code. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `void`, `spu_init_channels`, `spu_irq_setaffinity`, `spu_setup_kernel_slbs`.

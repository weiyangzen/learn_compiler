# Research: sources/linux/arch/powerpc/include/asm/spu_csa.h

## Purpose
SPU context-save-area layout describing spilled registers, local store snapshots, and stop-status encoding. The header comment frames it as spu_csa.h: Definitions for SPU context save area (CSA) Total number of 128-bit registers Definitions for various 'stopped' status conditions,.

## Important APIs/Data Structures
Important data structures or enums include `spu_reg128`, `spu_lscsa`, `spu_problem_collapsed`, `spu_priv1_collapsed`, `spu_priv2_collapsed`, `mfc_cq_sr`, `spu_state`, `mfc_tag_size_class_cmd`. Important compile-time constants/macros include `_SPU_CSA_H_`, `NR_SPU_GPRS`, `NR_SPU_SPRS`, `NR_SPU_REGS_PAD`, `NR_SPU_SPILL_REGS`, `SIZEOF_SPU_SPILL_REGS`, `SPU_SAVE_COMPLETE`, `SPU_RESTORE_COMPLETE`. The critical state is the SPU object layout, mailbox/MFC command encodings, and any save-area or priv1 callback table that other SPU management code dereferences directly.

## Control Flow
SPU runtime paths consume these declarations in a predictable sequence: allocate or locate an `spu`, prepare mailbox/MFC or context-save state, call low-level helpers such as the declared SPU operations, and then hand control back to the scheduler, fault handler, or SPU filesystem code.

## Dependencies
SPU headers depend on Cell-specific register definitions, scheduler/workqueue infrastructure, and MM/device types that own SPU lifetimes outside this file.

## Integration Points
These declarations integrate with Cell SPU scheduling, context-switching, SPUFS exposure, interrupt handling, and low-level mailbox/MFC fault logic that expects the shared SPU layouts and callbacks defined here.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. For SPU paths, layout drift in context-save structures, mailbox command encodings, or callback tables can corrupt SPU state, break scheduling, or cause hard-to-debug Cell-specific faults.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include successful SPU context save/restore, mailbox/DMA operations, SPUFS-visible state, and clean compilation of the Cell-specific SPU management code. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.

# Research: sources/linux/arch/arm/mm/abort-lv4t.S

## Purpose
This file implements the late-abort fixup path for ARMv4T-style CPUs. Unlike the early handlers, it decodes the faulting instruction in detail so it can undo writeback side effects before the generic abort handling proceeds.

## Important APIs/Data Structures
The entry point is `v4t_late_abort`. Important internal labels include `.data_arm_ldmstm`, `.data_arm_lateldrh*`, `.data_arm_lateldr*`, `.data_thumb_pushpop`, and `.data_thumb_ldmstm`. The code treats the saved register frame at `r2` as a mutable register array and uses `baddataabort` for unsupported instructions.

## Control Flow
The handler checks Thumb mode, captures FSR/FAR when MMU support exists, then decodes either the ARM or Thumb instruction fetched from `r4`. It uses jump tables to classify the access form, computes the register count or offset, and if writeback occurred it reconstructs the pre-abort base register value inside `pt_regs` before branching to `do_DataAbort`. Unknown forms branch to `baddataabort`.

## Dependencies
It depends on linkage/assembler headers, `PSR_T_BIT`, optional `CONFIG_CPU_CP15_MMU`, the `uaccess_disable` helper, and external `do_DataAbort`/`baddataabort`.

## Integration Points
This object is selected by `CONFIG_CPU_ABRT_LV4T`. It is tightly coupled to the common register-save layout because it rewrites saved general registers in place.

## Risks
The decoder covers a curated subset of ARM and Thumb load/store forms, so unsupported encodings intentionally fall out to `baddataabort`. Because it rewrites saved registers after a late abort, any decode bug can corrupt the fault frame and make recovery or reporting misleading.

## Test/Build Signals
Build selection is via `CONFIG_CPU_ABRT_LV4T`. Runtime validation should target faulting post-indexed, pre-indexed, LDM/STM, PUSH/POP, and Thumb LDM/STM cases to ensure base-register rollback is correct.

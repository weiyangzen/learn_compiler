# Research: sources/linux/arch/microblaze/include/asm/mmu_context_mm.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/mmu_context_mm.h`. It acts as a contract consumed by C or assembly code in the same architecture area. This function defines the mapping from contexts to VSIDs (virtual segment IDs). We use a skew on both the context and the high 4 bits of the 32-bit virtual address (the "effective segment ID") in order to spread out the entries in the MMU hash table.

## Important APIs/Data Structures
Primary declared types: task_struct, mm_struct. Declared entry points/helpers: set_context, steal_context, clear_bit, atomic_inc, get_mmu_context, mmu_context_init, destroy_context. Macro surface: _ASM_MICROBLAZE_MMU_CONTEXT_H, destroy_context, activate_mm.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as set_context, steal_context, clear_bit, atomic_inc, get_mmu_context, mmu_context_init, destroy_context. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_MMU_CONTEXT_H, destroy_context, activate_mm, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/atomic.h>, #include <linux/mm_types.h>, #include <linux/sched.h>, #include <asm/bitops.h>, #include <asm/mmu.h>, #include <asm-generic/mm_hooks.h>, #include <asm-generic/mmu_context.h>. Externally provided symbols referenced here: extern void set_context(mm_context_t context, pgd_t *pgd), extern unsigned long context_map[], extern mm_context_t next_mmu_context, extern atomic_t nr_free_contexts, extern struct mm_struct *context_mm[LAST_CONTEXT+1], extern void steal_context(void), extern void mmu_context_init(void). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably set_context, steal_context, clear_bit, atomic_inc, get_mmu_context, mmu_context_init, destroy_context.

## Risks
Low-level address-translation or cache-state changes can fail catastrophically: a wrong constant or ordering bug here tends to show up as early boot hangs, silent memory corruption, or machine-specific faults rather than tidy error returns. Interrupt and timer paths are concurrency-sensitive; mistakes can deadlock the platform, lose interrupts, skew timekeeping, or create hard-to-reproduce edge cases under load. Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.

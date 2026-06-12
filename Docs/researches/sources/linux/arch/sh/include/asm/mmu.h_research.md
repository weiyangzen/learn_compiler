# Research: sources/linux/arch/sh/include/asm/mmu.h

## Purpose
Describes SH MMU context state and CPU-dependent address translation metadata stored in `mm_context_t`.

## Important APIs/Data Structures
- Primary callable routines include `__in_29bit_mode`, `pmb_init`, `pmb_unmap`, `pmb_bolt_mapping`.
- Important macros and constants include `__MMU_H`, `PMB_PASCR`, `PMB_IRMCR`, `PASCR_SE`, `PMB_ADDR`, `PMB_DATA`, `NR_PMB_ENTRIES`, `PMB_E_MASK`, ....
- Direct include dependencies visible in the file are `<linux/errno.h>`, `<linux/threads.h>`, `<asm/page.h>`.

## Control Flow
- The file's executable flow is concentrated in `__in_29bit_mode`, `pmb_init`, `pmb_unmap`, `pmb_bolt_mapping`, which are the main entry points other SH code reaches.
- The key flow occurs during context allocation and task switches, where the definitions here determine how ASIDs or context IDs are assigned and recycled.

## Dependencies
- Direct include dependencies are `<linux/errno.h>`, `<linux/threads.h>`, `<asm/page.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_29BIT`, `CONFIG_BINFMT_ELF_FDPIC`, `CONFIG_MMU`, `CONFIG_PMB`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Scheduler and MM context-switch paths depend on these definitions when rotating address-space identifiers.

## Risks
- MMU context mistakes can leak address-space state across tasks or cause stale TLB entries to survive switches.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__in_29bit_mode`, `pmb_init`, `pmb_unmap`, `pmb_bolt_mapping`.
- File shape signal: this header is 107 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.

# Research: sources/linux/arch/m68k/include/asm/mmu_context.h

## Purpose
Declares MMU context or translation definitions.

## Important APIs/Data Structures
- Types: `struct task_struct`, `struct mm_struct`
- Call surface: `steal_context`, `atomic_inc`, `clear_bit`, `__volatile__`, `get_mmu_context`, `set_context`, `local_irq_save`, `mmu_write`, `pr_info`, `set_pte`
- Constants/macros: `__M68K_MMU_CONTEXT_H`, `NO_CONTEXT`, `LAST_CONTEXT`, `FIRST_CONTEXT`, `init_new_context`, `destroy_context`, `activate_mm`, `prepare_arch_switch`

## Control Flow
The header first pulls in `asm-generic/mm_hooks.h`, `linux/mm_types.h`, `asm/atomic.h`, `asm/bitops.h`, `asm/mcfmmu.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `steal_context`, `atomic_inc`, `clear_bit`, `__volatile__`, `get_mmu_context`.

## Dependencies
- Direct includes: `asm-generic/mm_hooks.h`, `linux/mm_types.h`, `asm/atomic.h`, `asm/bitops.h`, `asm/mcfmmu.h`, `asm/mmu.h`, `asm/sun3mmu.h`, `linux/sched.h`, `asm/setup.h`, `asm/page.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/mcfmmu.h`, `sources/linux/arch/m68k/include/asm/mmu.h`, `sources/linux/arch/m68k/include/asm/sun3mmu.h`, `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`, `sources/linux/arch/m68k/include/asm/page.h`
- External linkage points referenced or exported here include `next_mmu_context`, `nr_free_contexts`, `steal_context`, `get_free_context`, `clear_context`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `mcfmmu.h`, `mmu.h`, `sun3mmu.h`, `setup.h`, `setup.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.

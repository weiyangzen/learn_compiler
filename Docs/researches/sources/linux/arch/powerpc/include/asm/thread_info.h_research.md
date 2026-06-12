# Research: sources/linux/arch/powerpc/include/asm/thread_info.h

## Purpose
Thread-info layout and helpers for PowerPC kernel stacks, low-level flags, and per-thread accounting state. The header comment frames it as thread_info.h: PowerPC low-level thread information adapted from the i386 version by Paul Mackerras - Incorporating suggestions made by Linus Torvalds and Dave Miller.

## Important APIs/Data Structures
Key callable entry points include `arch_dup_task_struct`, `arch_setup_new_exec`, `clear_thread_local_flags`, `test_thread_local_flags`, `boundary`. Important data structures or enums include `thread_info`, `cpu_accounting_data`. Important compile-time constants/macros include `_ASM_POWERPC_THREAD_INFO_H`, `MIN_THREAD_SHIFT`, `THREAD_SHIFT`, `THREAD_SIZE`, `THREAD_ALIGN_SHIFT`, `THREAD_ALIGN`, `SLB_PRELOAD_NR`, `INIT_THREAD_INFO`. Its direct include surface ties it to `asm/asm-const.h`, `asm/page.h`, `linux/cache.h`, `asm/processor.h`, `asm/accounting.h`, `asm/ppc_asm.h`.

## Control Flow
These declarations sit on hot control-flow paths. Boot or scheduler code sets up per-CPU state first, then helpers such as `arch_dup_task_struct`, `arch_setup_new_exec`, `clear_thread_local_flags`, `test_thread_local_flags`, `boundary` participate in secondary CPU bring-up, context switching, topology queries, and low-level thread flag handling.

## Dependencies
Direct include dependencies are `asm/asm-const.h`, `asm/page.h`, `linux/cache.h`, `asm/processor.h`, `asm/accounting.h`, `asm/ppc_asm.h`. Conditional compilation is visibly shaped by `CONFIG_KASAN`, `CONFIG_THREAD_SHIFT`, `CONFIG_VMAP_STACK`, `CONFIG_SMP`, `CONFIG_LIVEPATCH_64`, `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, `CONFIG_PPC32`, `CONFIG_PPC64`.

## Integration Points
This header plugs into scheduler, hotplug, interrupt, and boot code that must agree on CPU numbering, topology masks, low-level thread flags, and how lazy architectural state is saved or restored.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_KASAN`, `CONFIG_THREAD_SHIFT`, `CONFIG_VMAP_STACK`, `CONFIG_SMP`, `CONFIG_LIVEPATCH_64`, `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `arch_dup_task_struct`, `arch_setup_new_exec`, `clear_thread_local_flags`, `test_thread_local_flags`.

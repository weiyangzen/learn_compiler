# Research: sources/linux/arch/arm/include/asm/irq.h

## Purpose
Use this value to indicate lack of interrupt

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `handle_IRQ`, `arch_trigger_cpumask_backtrace`, `nr_legacy_irqs`.
- Important data structures include structs `irqaction`, `pt_regs`.
- Notable macros or constants include `__ASM_ARM_IRQ_H`, `NR_IRQS_LEGACY`, `NR_IRQS`, `irq_canonicalize`, `NO_IRQ`, `arch_trigger_cpumask_backtrace`.
- Extern symbols referenced or declared here include `arch_trigger_cpumask_backtrace`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SPARSE_IRQ`, `CONFIG_SMP`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `handle_IRQ`, `arch_trigger_cpumask_backtrace`, `nr_legacy_irqs` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `mach/irqs.h`, `linux/cpumask.h`.
- Struct-level dependencies visible here include `irqaction`, `pt_regs`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SPARSE_IRQ`, `CONFIG_SMP`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `arch_trigger_cpumask_backtrace`, `handle_IRQ`, `nr_legacy_irqs`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_IRQ_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.

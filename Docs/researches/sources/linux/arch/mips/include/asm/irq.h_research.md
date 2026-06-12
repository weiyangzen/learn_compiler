# Research: sources/linux/arch/mips/include/asm/irq.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct pt_regs`, `struct irq_domain`, `struct cpumask`. Exported entry points include `on_irq_stack()`, `irq_canonicalize()`, `plat_irq_dispatch()`, `do_IRQ()`, `do_domain_IRQ()`, `arch_init_irq()`, `spurious_interrupt()`, `get_c0_fdc_int()`. The macro surface is anchored by `IRQ_STACK_SIZE`, `IRQ_STACK_START`, `irq_canonicalize`, `CP0_LEGACY_COMPARE_IRQ`, `CP0_LEGACY_PERFCNT_IRQ`, `arch_trigger_cpumask_backtrace`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `on_irq_stack()`, `irq_canonicalize()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/linkage.h`, `linux/smp.h`, `asm/mipsmtregs.h`, `irq.h`. Compile-time variation is controlled by `CONFIG_I8259`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 83 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.

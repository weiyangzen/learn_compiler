# Research: sources/linux/arch/xtensa/include/asm/irq.h

## Purpose
Defines Xtensa IRQ numbering limits and architecture IRQ entry declarations.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `return`, `migrate_irqs`, `xtensa_irq_map`, `xtensa_map_ext_irq`, `xtensa_get_ext_irq_no`.
- Important data structures mentioned here include `struct irqaction`, `struct irq_domain`.
- Important macros/constants include `_XTENSA_IRQ_H`, `PLATFORM_NR_IRQS`, `XTENSA_NR_IRQS`, `NR_IRQS`, `XTENSA_PIC_LINUX_IRQ`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.
- The implementation also relies on macro-style helpers such as `NR_IRQS`, `XTENSA_PIC_LINUX_IRQ`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/init.h`, `asm/core.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_PLATFORM_NR_IRQS`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/init.h`, `asm/core.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_IRQ_H`, `PLATFORM_NR_IRQS`, `XTENSA_NR_IRQS`, `NR_IRQS`, `XTENSA_PIC_LINUX_IRQ`.
- Configuration sensitivity is visible through `CONFIG_PLATFORM_NR_IRQS`.

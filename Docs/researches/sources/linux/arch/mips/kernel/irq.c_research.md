# Research: sources/linux/arch/mips/kernel/irq.c

## Purpose
This file provides core MIPS IRQ glue above the raw exception vectors. It allocates per-CPU IRQ stacks, initializes architecture IRQ handling, tracks spurious/error interrupts, and exposes the top-level `do_IRQ()` / `do_domain_IRQ()` entry points used by assembly.

## Important APIs/Data Structures
- `void *irq_stack[NR_CPUS]` holds the per-CPU IRQ stacks used by assembly entry code.
- `init_IRQ()` performs architecture-wide initialization and allocates those stacks.
- `do_IRQ()` and `do_domain_IRQ()` wrap generic IRQ dispatch with `irq_enter()` / `irq_exit()`.
- `irq_err_count` and `spurious_interrupt()` track unhandled interrupt noise.

## Control Flow
- Early boot runs `init_IRQ()`, marks all IRQs `noprobe`, optionally clears interrupt mask bits for VEIC systems, calls `arch_init_irq()`, and allocates one IRQ stack per possible CPU.
- The exception assembly in `genex.S` switches to `irq_stack[cpu]` and then calls `plat_irq_dispatch`, which ultimately reaches `do_IRQ()` or `do_domain_IRQ()`.
- `do_IRQ()` and `do_domain_IRQ()` perform optional stack overflow checks, then delegate to generic IRQ core helpers.

## Dependencies
- Depends on generic Linux IRQ infrastructure, stack sizing constants, and `arch_init_irq()` defined elsewhere in the architecture.
- Assembly entry code in `genex.S` consumes `irq_stack[]`.

## Integration Points
- Central integration node for all MIPS interrupt-controller backends.
- Exposes `/proc/interrupts` architecture lines through `arch_show_interrupts()`.
- Supports both direct Linux IRQ numbers and irqdomain-backed hardware IRQ dispatch.

## Risks
- IRQ stack allocation is essential for reliable nested interrupt handling; failure or wrong sizing can cause stack corruption.
- The file assumes `arch_init_irq()` and platform dispatchers are correct, so controller misconfiguration surfaces here as spurious or missing interrupts.

## Test/Build Signals
- Visible runtime signals include populated per-CPU IRQ stacks, functioning `/proc/interrupts` error counts, and successful device interrupt delivery through `do_IRQ()` or `do_domain_IRQ()`.
- `CONFIG_DEBUG_STACKOVERFLOW` adds extra runtime diagnostics for low-stack situations.

# Research: sources/linux/arch/riscv/kernel/irq.c

## Purpose
Initializes RISC-V interrupt handling infrastructure, exposes interrupt-controller lookup helpers, and manages per-CPU IRQ/softirq stacks and optional IRQ shadow call stacks.

## Important APIs/Data Structures
- Interrupt-controller lookup: `riscv_set_intc_hwnode_fn()`, `riscv_get_intc_hwnode()`, `riscv_get_hart_index()`.
- Stack setup: `init_irq_scs()`, `init_irq_stacks()`.
- Softirq path: `do_softirq_own_stack()`.
- Init/show hooks: `arch_show_interrupts()` and `init_IRQ()`.
- Per-CPU storage for `irq_stack_ptr` and `irq_shadow_call_stack_ptr`.

## Control Flow
Early init calls `init_IRQ()`, which allocates shadow call stacks and IRQ stacks as configured, initializes the irqchip hierarchy, panics if no architectural IRQ handler was installed, and then initializes SBI IPIs. During runtime, softirqs may be redirected to the dedicated IRQ stack if currently running on the thread stack. Helper logic also translates interrupt-controller logical indexes into firmware-defined hart indexes via the optional `riscv,hart-indexes` property.

## Dependencies
Depends on generic irqchip/domain code, OF node access through firmware nodes, shadow call stack support, softirq/IRQ stack helpers, and SBI IPI support.

## Integration Points
Feeds both the generic interrupt core and architecture stack-management code. `entry.S` consumes the per-CPU IRQ stack symbols when switching stacks.

## Risks
- If `handle_arch_irq` is not installed before `init_IRQ()`, the kernel panics.
- Stack allocation and per-CPU setup paths differ across `CONFIG_IRQ_STACKS`, `CONFIG_VMAP_STACK`, `CONFIG_SOFTIRQ_ON_OWN_STACK`, and shadow call stack options, increasing configuration surface area.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(riscv_get_intc_hwnode)` advertises reuse by irqchip code.
- Runtime signals include successful IRQ delivery, IPI stats in `arch_show_interrupts()`, and softirq execution on the expected stack.

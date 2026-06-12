# Research: sources/linux/arch/arm64/kernel/irq.c

## Purpose
Provides arm64 early IRQ/FIQ root-handler registration, per-CPU IRQ stack allocation, optional shadow call stack allocation for IRQ context, and the architecture `init_IRQ()` entry point.

## Important APIs/Data Structures
Main entry points are `set_handle_irq()`, `set_handle_fiq()`, `init_IRQ()`, and `do_softirq_own_stack()` when enabled. Per-CPU objects include `irq_stack_ptr`, `irq_shadow_call_stack_ptr`, and `nmi_contexts`.

## Control Flow
Boot-time `init_IRQ()` allocates IRQ stacks for each possible CPU, allocates separate IRQ SCS stacks if SCS is enabled, initializes irqchip infrastructure, and then synchronizes DAIF/PMR state if the platform uses IRQ priority masking. Root handlers default to panic stubs until a platform irqchip installs real callbacks via `set_handle_irq()` or `set_handle_fiq()`.

## Dependencies
Depends on generic irqchip init, vmap-stack allocation, optional shadow call stack support, softirq-on-own-stack support, NUMA-aware early allocation, and DAIF/sysreg helpers.

## Integration Points
This is the architecture-side setup code that bridges generic irqchip registration with arm64 exception-entry code expecting per-CPU IRQ stacks and handler pointers. Softirq own-stack support plugs into the generic softirq engine.

## Risks
If no root handler is installed, taking an IRQ or FIQ panics immediately. Stack allocation must succeed for every possible CPU early in boot, and the PMR/DAIF synchronization path matters on systems using interrupt priority masking.

## Test/Build Signals
Runtime signals include `pr_info` messages naming installed root handlers and WARNs if priority masking state is inconsistent. Build signals are the various config-gated per-CPU resources.

# Research: sources/linux/arch/x86/kernel/irq_64.c

## Purpose
Provides the 64-bit-specific per-CPU hardirq stack allocation and mapping logic. Compared with 32-bit, the dispatch path itself stays in common code; this file mainly ensures that each CPU has a usable IRQ stack, optionally backed by VMAP guard pages.

## Important APIs/Data Structures
- Per-CPU `hardirq_stack_inuse` and `irq_stack_backing_store` hold stack usage state and the physical backing pages for each CPU's IRQ stack.
- `map_irq_stack()` either vmaps the backing store with guard pages or points directly at the per-CPU backing store when VMAP stacks are unavailable.
- `irq_init_percpu_irqstack()` is the public allocator/initializer used during CPU bring-up.

## Control Flow
When a CPU needs its IRQ stack initialized, `irq_init_percpu_irqstack()` first checks whether a stack pointer already exists. If not, it calls `map_irq_stack()`, which either gathers the backing store pages and vmaps them into a guarded virtual range or uses the raw per-CPU storage directly. In both cases it stores the top-of-stack pointer in `hardirq_stack_ptr` with the final stack adjustment already applied so the hot path does not need to compute it later.

## Dependencies
Depends on per-CPU storage, optional VMAP-stack support, page-to-physical conversion helpers, and the common `hardirq_stack_ptr` exported from `irq.c`.

## Integration Points
This file is called from early IRQ initialization and CPU hotplug paths so that the common x86-64 interrupt entry code always has a per-CPU hardirq stack available. It complements, rather than duplicates, the shared dispatch in `irq.c`.

## Risks
If the VMAP path fails or stores the wrong top-of-stack value, hardirq entry will fail in a context with almost no recovery options. The non-VMAP fallback trades away guard pages, so stack overflow detection is weaker on those builds.

## Test/Build Signals
Build signals are successful compilation under both `CONFIG_VMAP_STACK` and fallback configurations. Runtime signals are simply that CPU IRQ stack initialization succeeds and interrupts can execute on those stacks without guard-page faults or pointer corruption.

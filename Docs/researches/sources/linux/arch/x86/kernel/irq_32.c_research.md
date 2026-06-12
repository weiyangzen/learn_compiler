# Research: sources/linux/arch/x86/kernel/irq_32.c

## Purpose
Implements the 32-bit-specific hardirq and softirq stack handling around the common x86 IRQ path. It decides when to switch from the current task stack to a per-CPU IRQ stack, allocates those per-CPU stacks, and optionally routes softirq processing onto its own stack.

## Important APIs/Data Structures
- Per-CPU `softirq_stack_ptr` stores the separate softirq stack backing for each CPU.
- `irq_init_percpu_irqstack()` allocates hardirq and softirq stacks for a given CPU.
- `execute_on_irq_stack()` performs the actual hardirq stack switch and invokes the descriptor's `handle_irq` callback.
- `do_softirq_own_stack()` runs `__do_softirq()` on the per-CPU softirq stack when configured.
- `__handle_irq()` is the 32-bit wrapper that either uses the IRQ stack or falls back to handling on the current stack.

## Control Flow
On each interrupt, `__handle_irq()` optionally checks for low stack space under `CONFIG_DEBUG_STACKOVERFLOW`, then decides whether to stay on the current stack or switch to the per-CPU hardirq stack. If the CPU is already on the IRQ stack because a hardirq interrupted another hardirq, it avoids re-switching and just handles the descriptor inline. Otherwise it saves the current `%esp` at the base of the IRQ stack, optionally prints an overflow warning on that safe stack, and calls the low-level handler via a thunked stack exchange sequence. Softirq processing mirrors the pattern by saving the old stack pointer at the base of the softirq stack before calling `__do_softirq()` there.

## Dependencies
Depends on per-CPU hardirq stack storage exported from `irq.c`, generic IRQ descriptors, page allocator helpers for stack allocation, user-mode detection helpers, and optional stack-overflow debugging support.

## Integration Points
This file is called from the common interrupt-dispatch code in `irq.c` on 32-bit kernels. It is the architecture-specific stack-management layer that keeps nested interrupts and softirqs from exhausting the task stack.

## Risks
Stack-switch code is always fragile because it manipulates raw `%esp` and relies on exact stack layout conventions. A bug here would not just mis-handle one interrupt; it could corrupt return state or mask true stack-overflow conditions.

## Test/Build Signals
Build signals are configuration branches for stack-overflow debugging and separate softirq stacks compiling cleanly. Runtime signals include correct nested hardirq handling, optional overflow warnings instead of silent corruption, and successful softirq execution on the dedicated stack.

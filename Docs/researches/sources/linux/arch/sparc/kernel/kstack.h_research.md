# Research: sources/linux/arch/sparc/kernel/kstack.h

## Purpose
This header provides SPARC kernel-stack validation helpers and hardirq stack switching primitives. It is used by trap/NMI code that needs to validate trap frames and run selected handlers on the dedicated interrupt stack.

## Important APIs and Data Structures
- `kstack_valid(struct thread_info *tp, unsigned long sp)` checks whether a stack pointer lies within the task, hardirq, or softirq stack ranges and is 16-byte aligned.
- `kstack_is_trap_frame(struct thread_info *tp, struct pt_regs *regs)` validates that a `pt_regs` pointer lies in a plausible stack area and carries the expected `PT_REGS_MAGIC`.
- `set_hardirq_stack()` conditionally switches `%sp` to the current CPU's hardirq stack.
- `restore_hardirq_stack()` restores the original `%sp`.

## Control Flow
The validation helpers first test the current task stack range, then fall back to per-CPU hardirq and softirq stacks when those are configured. `set_hardirq_stack()` reads the live stack pointer, checks whether execution is already on the hardirq stack, and only rewrites `%sp` when a switch is needed. `restore_hardirq_stack()` is the inverse primitive.

## Dependencies
- Stack layout constants from `thread_info`, `THREAD_SIZE`, `STACK_BIAS`, and `struct sparc_stackf`.
- Per-CPU interrupt stack globals `hardirq_stack[]` and `softirq_stack[]`.
- `struct pt_regs` layout and trap-frame magic from SPARC headers.

## Integration Points
- `nmi.c` uses `set_hardirq_stack()`/`restore_hardirq_stack()` in the pseudo-NMI handler.
- Any SPARC trap-walking or backtrace code can use `kstack_valid()` and `kstack_is_trap_frame()` to reject bogus frames.

## Risks
- These helpers assume exact stack geometry; any mismatch with trap-frame layout or stack allocation policy can cause false validation failures or unsafe acceptance.
- The hardirq stack switch is raw inline assembly on `%sp`; using it in the wrong context can corrupt execution state.

## Test/Build Signals
- Header-only code, so the main signal is inclusion by trap/NMI paths rather than standalone linkage.
- Uses `always_inline` for the stack-switch helpers, indicating they are expected on hot paths and must compile cleanly with SPARC register constraints.

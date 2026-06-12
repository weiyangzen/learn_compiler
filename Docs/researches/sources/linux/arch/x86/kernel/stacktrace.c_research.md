# Research: sources/linux/arch/x86/kernel/stacktrace.c

## Purpose
Provides x86 stack walking helpers for kernel and user stacks, including a stricter "reliable" walk mode used when callers need corruption-sensitive unwinding.

## Important APIs and Data Structures
- `arch_stack_walk()` is the normal kernel stack walker.
- `arch_stack_walk_reliable()` rejects ambiguous or corrupted unwind states.
- `arch_stack_walk_user()` walks user frames by following frame pointers.
- `unwind_state` and unwind helpers from `asm/unwind.h` are the main internal machinery.

## Control Flow
`arch_stack_walk()` optionally emits the current `regs->ip` first, then iterates frames with `unwind_start()`, `unwind_next_frame()`, and `unwind_get_return_address()`. The reliable variant adds validation: it rejects unwind errors, NULL return addresses, and certain stacked kernel-mode register frames when frame pointers may be unreliable. The user walker emits the initial `ip`, then repeatedly copies a `stack_frame_user` from userspace with page faults disabled, checking ordering and presence of a return address before consuming the next frame.

## Dependencies
Relies on the x86 unwind backend, task stack helpers, frame-pointer-based user ABI assumptions, and safe user-memory access primitives.

## Integration Points
Consumed by generic stacktrace facilities, sched/debug code, and any architecture-independent caller that needs x86 implementations for kernel or user backtraces.

## Risks
Reliable unwinding is intentionally conservative; it would rather fail than return misleading frames. User walking assumes frame-pointer chains, so optimized or hand-written user code may truncate traces. Kernel generated code not recognized by `__kernel_text_address()` or unwind metadata can also cause false negatives.

## Test/Build Signals
Signals include meaningful kernel backtraces, reliable unwinder acceptance in supported contexts, and expected failure returns on corrupted or unsupported stacks. Build/runtime behavior varies with the unwind backend and `CONFIG_FRAME_POINTER`.

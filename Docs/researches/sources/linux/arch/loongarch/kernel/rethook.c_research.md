# Research: sources/linux/arch/loongarch/kernel/rethook.c

## Purpose
Implements the minimal LoongArch architecture glue for generic `rethook`, redirecting function returns through an assembly trampoline and back into generic rethook handling.

## Important APIs/data structures
- `arch_rethook_prepare()` captures the original return address in `struct rethook_node` and overwrites `regs->regs[1]` with the trampoline address.
- `arch_rethook_trampoline_callback()` calls `rethook_trampoline_handler(regs, 0)`.
- `NOKPROBE_SYMBOL()` annotations protect the callback and trampoline from probing.

## Control flow
- When a rethook is armed, the prepare hook stores the original RA in the node and points RA at `arch_rethook_trampoline`.
- When the function returns, the trampoline saves register state, calls back into `arch_rethook_trampoline_callback()`, receives the next return address, restores registers, and jumps there.

## Dependencies
- Generic rethook core and `pt_regs` register conventions.
- Assembly trampoline defined in `rethook_trampoline.S`.

## Integration points
- Shared conceptually with ftrace function-graph style return redirection, but routed through generic `rethook`.

## Risks
- Return-address replacement is inherently sensitive; wrong RA handling would break arbitrary instrumented returns.
- The trampoline must stay non-probed to avoid recursive trap loops.

## Test/build signals
- No standalone init; functionality is exercised indirectly by any kernel feature using generic rethook on LoongArch.

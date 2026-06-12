# Research: sources/linux/arch/s390/kernel/rethook.c

## Purpose
This file provides the s390 architecture hooks for the generic `rethook` infrastructure. It rewrites function return addresses to a trampoline, restores the real address when needed, and hands control back to the common rethook handler.

## Important APIs/data structures
- `arch_rethook_prepare(struct rethook_node *rh, struct pt_regs *regs, bool mcount)`.
- `arch_rethook_fixup_return(struct pt_regs *regs, unsigned long correct_ret_addr)`.
- `arch_rethook_trampoline_callback(struct pt_regs *regs)`.
- External trampoline symbol `arch_rethook_trampoline` declared in assembly elsewhere.
- All entry points are marked `NOKPROBE_SYMBOL`.

## Control flow
- `arch_rethook_prepare()` snapshots the original return address from `%r14` and current frame pointer from `%r15` into the `rethook_node`, then overwrites `%r14` with the trampoline address.
- If the core needs to repair the return path, `arch_rethook_fixup_return()` simply puts the real return address back into `%r14`.
- When the trampoline runs, it calls `arch_rethook_trampoline_callback()`, which forwards to `rethook_trampoline_handler()` using the current frame pointer.

## Dependencies
- Generic rethook core and kprobes probing exclusions.
- s390 calling convention where `%r14` is the return address and `%r15` is the frame/stack register of interest.

## Integration points
- Used by ftrace/kprobes/rethook users needing return interception on s390.
- The callback declaration is exposed through local header `rethook.h`.

## Risks
- The implementation is tiny but convention-critical; any ABI drift in which registers hold return/frame state would break all return hooks.
- Trampoline code must remain unprobeable to avoid recursion, hence the mandatory `NOKPROBE_SYMBOL` annotations.

## Test/build signals
- Build signals: exported `NOKPROBE_SYMBOL` markers and successful linkage against the assembly trampoline.
- Runtime validation is indirect through rethook users such as kprobes/ftrace return handlers.

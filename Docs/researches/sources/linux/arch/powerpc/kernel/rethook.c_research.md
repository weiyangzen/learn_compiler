# Research: sources/linux/arch/powerpc/kernel/rethook.c

## Purpose
`rethook.c` implements the PowerPC architecture glue for the generic rethook facility by providing a trampoline function, kprobe handler, and return-address rewrite helpers.

## Important APIs/Data Structures
- `arch_rethook_trampoline`: assembly trampoline consisting of `nop; blr`.
- `trampoline_rethook_handler()`: kprobe pre-handler that delegates to `rethook_trampoline_handler()`.
- `arch_rethook_prepare()`: saves the original return address and stack frame into `struct rethook_node` and redirects LR to the trampoline.
- `arch_rethook_fixup_return()`: restores return flow after hook processing.
- `arch_init_kprobes()`: registers the trampoline kprobe.

## Control Flow
- The trampoline symbol exists solely as a probepoint where returning functions land after `arch_rethook_prepare()` rewrites `regs->link`.
- When the kprobe fires, `trampoline_rethook_handler()` calls the generic rethook handler with current regs and frame pointer.
- `arch_rethook_fixup_return()` supports both trap-based and optprobe-based paths by updating both `nip` and `link` to the original return address.
- Initialization registers a permanent kprobe against `arch_rethook_trampoline`.

## Dependencies
- Depends on generic kprobes and rethook infrastructure, plus PowerPC `pt_regs` conventions for `link`, `nip`, and `gpr[1]`.
- Marks hook-critical functions with `NOKPROBE_SYMBOL` to avoid recursive probing.

## Integration Points
- Used by generic rethook/kretprobe-style logic to instrument function returns on PowerPC.
- Ties return-address manipulation directly to the PowerPC LR/`blr` calling convention.

## Risks
- Return fixup is highly architecture-specific; an incorrect `nip` adjustment would return to the wrong instruction on the trap path.
- Because the trampoline is probed by kprobes, recursion avoidance is mandatory.

## Test/Build Signals
- Successful `register_kprobe(&trampoline_p)` from `arch_init_kprobes()` is the immediate initialization signal.
- Comments explicitly document the two execution paths that `arch_rethook_fixup_return()` must satisfy, which is the key behavioral contract.

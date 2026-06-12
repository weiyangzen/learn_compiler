# Research: sources/linux/arch/powerpc/kernel/kprobes-ftrace.c

## Purpose
This file implements the optimized PowerPC kprobes path that uses ftrace callbacks instead of instruction-by-instruction trap emulation for eligible probe sites.

## Important APIs/data structures
- Main callback: `kprobe_ftrace_handler`.
- Preparation hook: `arch_prepare_kprobe_ftrace`.
- Key kprobes state: `struct kprobe`, `struct kprobe_ctlblk`, per-CPU `current_kprobe`.
- Ftrace helpers: `ftrace_test_recursion_trylock`, `ftrace_get_regs`.

## Control flow
- `kprobe_ftrace_handler` first rejects globally disabled ftrace-kprobe handling and protects against recursion with the ftrace recursion lock.
- It reconstructs `pt_regs`, resolves the `kprobe` by the current NIP, and ignores missing or disabled probes.
- If a kprobe is already running, it increments the miss count.
- Otherwise it adjusts `regs->nip` backward to emulate a pre-handler view, marks the current kprobe active, runs the probe pre-handler, and if the pre-handler does not redirect execution it advances the NIP back past the mcount instruction and optionally runs the post-handler as a synthetic single-step completion.
- It always clears `current_kprobe` before exit and drops the recursion lock.
- `arch_prepare_kprobe_ftrace` marks the arch instruction slot as not using a copied instruction and leaves boostability unset.

## Dependencies
- Generic kprobes, ftrace, hardirq, and preemption headers.
- PowerPC-specific NIP semantics around `MCOUNT_INSN_SIZE`.

## Integration points
- Registered into the kprobes-on-ftrace optimization path.
- Shares probe lookup, status tracking, and miss accounting with the generic kprobes core.
- Operates on ftrace-supplied register frames rather than trap-generated ones.

## Risks
- The NIP adjustment is architecture-specific; incorrect offsets would run handlers at the wrong logical instruction point.
- Recursive probe handling is intentionally conservative; mistakes can deadlock or corrupt probe state.
- The synthetic post-handler path assumes a nop-like single-step model for the ftrace site.

## Test/build signals
- Validation requires kprobes-on-ftrace coverage, including nested probe misses and pre/post handler behavior.
- No explicit tests are in the file.

# Research: sources/linux/arch/x86/kernel/uprobes.c

## Purpose
This file implements the x86 architecture backend for user-space probes, covering instruction validation, out-of-line execution, uretprobe trampolines, optimized probes, and trap handling.

## Important APIs/data structures
- Opcode-acceptance bitmaps `good_insns_32`, `good_insns_64`, `good_2byte_insns`.
- `uprobe_init_insn()` and `arch_uprobe_analyze_insn()`: decode and classify whether an instruction can be probed and how it must be fixed up.
- `struct uprobe_xol_ops`: backend-specific operations for emulation, pre/post out-of-line execution, and abort cleanup.
- `struct uprobe_trampoline`, trampoline mapping state, and `arch_uretprobe_trampoline()`: return-probe trampoline machinery.
- `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `arch_uprobe_abort_xol()`, `arch_uprobe_skip_sstep()`: execution control around single-step or emulated handling.
- Optimization path: `set_swbp()`, `set_orig_insn()`, `arch_uprobe_optimize()`, and helpers that replace breakpoints with relative-call trampolines when safe.

## Control flow
- Probe analysis starts in `arch_uprobe_analyze_insn()`. It decodes the original instruction, rejects unsafe prefixes or unsupported opcodes, optionally enables optimization for 5-byte NOPs on x86_64, and chooses specialized XOL ops for branches or pushes when possible.
- Default handling records fixups such as `UPROBE_FIX_IP`, `UPROBE_FIX_CALL`, `UPROBE_FIX_SETF`, and RIP-relative scratch-register restoration.
- At runtime, `arch_uprobe_pre_xol()` runs backend pre-hooks, redirects `regs->ip` to the out-of-line copy, forces TF single-step, and saves trap/TF state in `current->utask`.
- After the single step, `arch_uprobe_post_xol()` restores saved trap state, applies IP/stack/register fixups, and optionally sends `SIGTRAP` if TF semantics require it.
- Some instructions skip single-step entirely: branch/push emulation paths compute the final architectural state directly in `arch_uprobe_skip_sstep()`.
- Uretprobe support on x86_64 can use a syscall-based trampoline. `SYSCALL_DEFINE0(uretprobe)` validates the trampoline call site, reconstructs user register state from the user stack, invokes `uprobe_handle_trampoline()`, and prepares a return path compatible with `sysret`.
- Probe optimization on x86_64 allocates or reuses a nearby trampoline page, rewrites a 5-byte NOP into a relative call to that trampoline, and can undo the optimization if necessary.
- `arch_uprobe_exception_notify()` hooks `DIE_INT3` and `DIE_DEBUG` notifications to route traps into generic uprobe pre/post-step notifiers.

## Dependencies
- Generic uprobe core, ptrace/register state, user access, syscall support, die/kdebug notifier framework, instruction decoder/evaluator, mmu context, and x86 nop helpers.
- x86_64-specific pieces depend on syscall ABI conventions, shadow stack helpers, and the ability to allocate reachable trampolines in user address space.

## Integration points
- Implements the architecture contract expected by generic uprobes/uretprobes through numerous `arch_uprobe_*` and `arch_uretprobe_*` hooks.
- Installs an init hook via `arch_uprobes_init()` and participates in trap-notifier handling through `arch_uprobe_exception_notify()`.
- Optimized probe logic integrates with VMA lookup, `mmap_write_lock()`, and opcode patching helpers.
- Trampoline state is per-mm (`arch_uprobe_init_state()` / `arch_uprobe_clear_state()`), tying the backend into process memory-management lifecycle.

## Risks
- The instruction support matrix is intentionally conservative but still large; misclassification could single-step unsafe instructions or corrupt user state.
- RIP-relative rewriting and scratch-register selection are architecture-specific and delicate, especially around exotic implicit-register instructions.
- The optimized-probe path changes live user text with relative calls and must honor reachability and page-boundary constraints.
- Signal, TF, and shadow-stack interactions are subtle; this file explicitly carries compatibility logic for `sysret`, `iret`, and blocked single-step state.

## Test/build signals
- Runtime failure signals include `SIGILL`, `SIGSEGV`, explicit `pr_err()` on clobbered return addresses, and notifier-driven trap handling.
- `arch_uprobe_analyze_insn()` returning `-ENOTSUPP` or `-ENOEXEC` is a direct compatibility signal for unsupported instruction classes.
- The x86_64-only optimization path and syscall trampoline path provide distinct architecture-specific behavior that targeted selftests would need to cover.

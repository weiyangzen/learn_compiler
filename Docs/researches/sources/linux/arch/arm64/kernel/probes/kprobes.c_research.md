# Research: sources/linux/arch/arm64/kernel/probes/kprobes.c

## Purpose
- Implements the arm64 architecture backend for kprobes and kretprobes, including probe preparation, breakpoint insertion, single-step execution, simulation fallback, and trap handling.
- Maintains per-CPU current-probe state so nested exceptions and reentry can be managed safely.

## Important APIs/Data Structures
- Per-CPU state: `current_kprobe` and `kprobe_ctlblk`.
- `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `arch_remove_kprobe()`: lifecycle hooks used by generic kprobes.
- Breakpoint handlers: `kprobe_brk_handler()`, `kprobe_ss_brk_handler()`, `kretprobe_brk_handler()`, and `kprobe_fault_handler()`.
- `arch_prepare_kretprobe()` swaps LR for `__kretprobe_trampoline`.

## Control Flow
- Probe registration validates alignment and exception-table safety, decodes the instruction, optionally allocates an execute-out-of-line slot, and prepares either slot text or pure simulation state.
- On probe hit, `kprobe_brk_handler()` runs the optional pre-handler, then either redirects PC to the slot or simulates the instruction directly.
- Completion flows through `post_kprobe_handler()`, which restores PC/LR state, handles nested probes, and invokes the post-handler.
- Separate trap paths recover from page faults during single-step, recognize slot-completion breakpoints, and route kretprobe trampoline hits back into generic kretprobe logic.

## Dependencies
- Depends on text patching, execmem, cache maintenance, debug monitors, exception tables, and generic kprobes infrastructure.
- Uses decoder/simulator helpers from `decode-insn.c` and architecture trap/register helpers from arm64 core code.

## Integration Points
- Registers with generic kprobes/kretprobes through the `arch_*` hooks and debug exception handlers.
- Blacklists critical text ranges such as entry, irqentry, and hypervisor mappings to avoid probing unsafe code.

## Risks
- Per-CPU state plus interrupt masking are central assumptions; incorrect nesting or migration handling can corrupt probe state.
- Text patching and execute-out-of-line slot setup must preserve I-cache coherency and control-flow correctness.
- Reentered probes in unsupported states deliberately `BUG()`, so unexpected recursion is catastrophic.

## Test/Build Signals
- Built only with `CONFIG_KPROBES`.
- Runtime signals include probe registration failures, blacklist exposure via debugfs, missed-probe accounting, and explicit warnings on unrecoverable reentry.


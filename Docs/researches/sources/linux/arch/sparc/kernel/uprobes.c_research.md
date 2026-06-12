# Research: sources/linux/arch/sparc/kernel/uprobes.c

## Purpose
This file implements SPARC-specific uprobe support: planting out-of-line instructions, single-step trap handling, post-step PC fixups, and uretprobe return-address hijacking.

## Important APIs/Data Structures
- Core entry points: `arch_uprobe_copy_ixol()`, `arch_uprobe_analyze_insn()`, `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `arch_uprobe_abort_xol()`, and `arch_uretprobe_hijack_return_addr()`.
- Trap entry: `uprobe_trap()`.
- Notifier hook: `arch_uprobe_exception_notify()`.
- Uses `struct arch_uprobe_task`, `struct uprobe_task`, and standard `pt_regs`.

## Control Flow
- IXOL setup copies the probed instruction to a per-task execution slot and appends a single-step trap instruction.
- Branches with annul bits are rewritten in the copy so the single-step trap in the delay slot still executes.
- `arch_uprobe_pre_xol()` saves original `tpc/tnpc` and redirects execution to the IXOL slot.
- After the single-step trap, `arch_uprobe_post_xol()` reconstructs the real next PC and fixes call/jmpl return-PC side effects.
- `uprobe_trap()` is entered from software trap slots `0x173` and `0x174`, validates user mode, and drives the die notifier path.
- The notifier converts `DIE_BPT` and `DIE_SSTEP` into generic uprobe pre/post-step notifications.

## Dependencies
- Depends on generic uprobe infrastructure, `kmap_atomic()` page writes, kernel die notifiers, and SPARC PC/register conventions.
- Uses `flushw_all()` for hard jmpl return-slot cases that spill into register-window stack memory.

## Integration Points
- Trap vectors in `ttable_64.S` reserve dedicated uprobe trap slots.
- Generic kernel uprobe code calls these arch hooks during probe insertion and execution.
- Return-probe support depends on `%i7/%o7` style call-return conventions.

## Risks
- Delay-slot and annul semantics are architecture-specific; bad IXOL rewriting would mis-single-step branches.
- `retpc_fixup()` writes either register slots or user stack frames depending on the destination register, so stack-width detection must stay correct.
- `arch_uprobe_analyze_insn()` currently accepts everything, which keeps policy simple but pushes more cases into runtime behavior.

## Test/Build Signals
- The file is small but tied to trap-slot ABI and generic uprobe callbacks; linker or runtime failures surface quickly if symbols drift.
- Presence of both `DIE_BPT` and `DIE_SSTEP` paths signals reliance on the common die-notifier framework rather than bespoke trap handling.


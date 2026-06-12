# Research: sources/linux/arch/mips/kernel/uprobes.c

## Purpose
Implements the MIPS architecture backend for uprobes and uretprobes. It validates probed instructions, manages execute-out-of-line (XOL) single-stepping, and translates trap notifications into generic uprobe state transitions.

## Important APIs/Data Structures
- `arch_uprobe_analyze_insn()` validates the probed instruction and prepares the XOL slot.
- `is_trap_insn()` recognizes MIPS trap/break variants.
- `arch_uprobe_pre_xol()` and `arch_uprobe_post_xol()` manage EPC/trap state around XOL execution.
- `arch_uprobe_exception_notify()` handles `DIE_UPROBE` and `DIE_UPROBE_XOL`.
- `arch_uretprobe_hijack_return_addr()`, `arch_uprobe_copy_ixol()`, `uprobe_get_swbp_addr()`, and `arch_uprobe_skip_sstep()` fill out the architecture contract.

## Control Flow
- On probe registration, `arch_uprobe_analyze_insn()` rejects unaligned addresses and compact branches, then copies either the original instruction or its delay-slot companion into the XOL buffer.
- When a probe traps, `arch_uprobe_pre_xol()` computes the resume EPC, including branch emulation for delay-slot instructions, stores the old trap number, marks the thread as inside XOL, and redirects EPC to the XOL page.
- After single-step completion, `arch_uprobe_post_xol()` restores `trap_nr` and resume EPC.
- If the XOL path traps or aborts, `arch_uprobe_xol_was_trapped()` and `arch_uprobe_abort_xol()` tell the generic core how to recover.
- Exception notifications delegate to generic `uprobe_pre_sstep_notifier()` and `uprobe_post_sstep_notifier()` for userspace traps only.

## Dependencies
- Depends on MIPS branch-analysis helpers, trap-number conventions in thread state, page mapping helpers, icache flushing, and generic uprobe notifier functions.
- Includes `probes-common.h` for shared MIPS probe definitions.

## Integration Points
- Hooks directly into the generic uprobes core through the arch-specific API surface.
- Consumes die notifications originating from the trap subsystem.
- Works with the thread resume path in `signal.c` via `_TIF_UPROBE`.

## Risks
- Compact branches are explicitly unsupported, so some userspace instruction patterns cannot be probed.
- Delay-slot handling is subtle because resume EPC may need branch emulation before XOL.
- Trap-number bookkeeping is central to distinguishing genuine user faults from XOL bookkeeping mistakes.

## Test/Build Signals
- Build signal is the full set of `arch_uprobe_*` entry points required by generic uprobes.
- No local self-tests exist.
- Runtime confidence depends on user-space probe insertion, single-step execution, delayed-branch probes, and uretprobe return hijacking.

# Research: sources/linux/arch/powerpc/kernel/uprobes.c

## Purpose
This file implements the PowerPC architecture hooks for uprobes and uretprobes, covering probe validation, out-of-line execution setup, trap notification handling, and return-address hijacking.

## Important APIs/Data Structures
- `arch_uprobe_analyze_insn()` validates alignment, prefixed-instruction placement, and single-step capability.
- `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, and `arch_uprobe_abort_xol()` manage out-of-line execution state in `current->utask->autask`.
- `arch_uprobe_exception_notify()` handles `DIE_BPT` and `DIE_SSTEP` notifiers.
- `arch_uprobe_skip_sstep()` uses `emulate_step()` to avoid hardware single-step when software emulation suffices.
- `arch_uretprobe_hijack_return_addr()` and `arch_uretprobe_is_alive()` provide return-probe mechanics.

## Control Flow
Registration begins with `arch_uprobe_analyze_insn()`, which rejects unsupported or misaligned probe sites. On probe hit, pre-XOL logic saves the old trap number, points the task at the XOL slot, and enables single-step. After execution, post-XOL restores the saved trap state, advances the IP to the next original instruction location, and disables single-step. Exception notification bridges low-level breakpoint/single-step traps to generic uprobes notifier helpers.

## Dependencies
- Generic uprobes core, notifier framework, `struct pt_regs`, and task/thread state.
- PowerPC instruction helpers from `asm/inst.h` and single-step support from `asm/sstep.h`.

## Integration Points
- Sits between the generic uprobes infrastructure and PowerPC trap/step handling.
- Uses thread `trap_nr`, IP helpers, and register state conventions defined elsewhere in the architecture code.

## Risks
- Prefixed Power10-era instructions introduce alignment and length corner cases; the file explicitly blocks one unsafe placement.
- The code assumes trap-number conventions and single-step semantics used elsewhere in the architecture. Changes in trap paths can silently break XOL detection.
- Incorrect IP fixup after XOL would resume at the wrong instruction and corrupt traced processes.

## Test/Build Signals
- Built with uprobes support; functionality is exercised by user-space tracing and perf/probe tooling rather than standalone tests.
- Ratelimited `pr_info` messages provide direct signals when probe registration is rejected for unsupported instructions.

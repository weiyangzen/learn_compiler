# Research: sources/linux/arch/arm/probes/uprobes/core.c

## Purpose
This is the ARM architecture backend for uprobes runtime handling. It validates probed instructions, installs ARM software breakpoints, prepares execution-out-of-line state, and hooks ARM undefined-instruction traps so the generic uprobe core can drive pre- and post-single-step notifications.

## Important APIs/data structures
- `is_swbp_insn()`, `set_swbp()`: identify and write ARM uprobe breakpoint opcodes.
- `arch_uprobe_analyze_insn()`: decodes a candidate instruction and prepares `struct arch_uprobe`.
- `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `arch_uprobe_abort_xol()`: manage XOL control transfer and recovery.
- `arch_uprobe_ignore()`, `arch_uprobe_skip_sstep()`, `arch_uprobe_xol_was_trapped()`: policy helpers used by generic uprobes.
- `arch_uretprobe_hijack_return_addr()`: overwrites `LR` with the return trampoline.
- `uprobe_trap_handler()`: dispatches ARM breakpoint and single-step trap opcodes to generic notifier hooks.
- `struct undef_hook uprobes_arm_break_hook` and `uprobes_arm_ss_hook`: undefined-instruction hooks registered at init.

## Control flow
- Probe setup enters through `arch_uprobe_analyze_insn()`. It rejects unaligned addresses, copies the original instruction into `ixol[0]`, appends a single-step trap in `ixol[1]`, decodes the instruction via `arm_probes_decode_insn()`, and chooses simulation or XOL execution based on the decoder result. It also derives a conditional breakpoint opcode by preserving the probed instruction's condition field.
- At runtime `arch_uprobe_ignore()` checks the instruction condition codes; if they fail, it advances `PC` by 4 and suppresses execution.
- If the instruction was marked simulatable, `arch_uprobe_skip_sstep()` invokes the decoder-provided `insn_singlestep()` directly instead of using an XOL slot.
- Otherwise `arch_uprobe_pre_xol()` runs optional architecture prehandlers, saves `thread.trap_no`, stamps a sentinel trap number, and redirects `regs->ARM_pc` to the task's XOL slot.
- After the single-step trap, `arch_uprobe_post_xol()` restores the prior trap number, advances execution to `utask->vaddr + 4`, and runs any posthandler.
- If execution aborts, `arch_uprobe_abort_xol()` restores `trap_no` and rewinds the instruction pointer to the original probed address.
- `uprobe_trap_handler()` is invoked by the undefined-instruction hooks and forwards breakpoint traps to `uprobe_pre_sstep_notifier()` and single-step traps to `uprobe_post_sstep_notifier()`.

## Dependencies
- Generic uprobes core interfaces from `<linux/uprobes.h>`.
- ARM opcode helpers from `<asm/opcodes.h>` and undefined-instruction hook support from `<asm/traps.h>`.
- ARM probe decoder tables from `../decode.h`, `../decode-arm.h`, and `uprobes_probes_actions` defined in `actions-arm.c`.
- Thread/task state via `current->utask`, `current->thread.trap_no`, and `struct pt_regs`.

## Integration points
- Registers its trap hooks with `register_undef_hook()` at `device_initcall(arch_uprobes_init)`.
- Calls generic uprobe notifications `uprobe_pre_sstep_notifier()` and `uprobe_post_sstep_notifier()`.
- Shares `struct arch_uprobe` fields and helper prototypes with `core.h` and `actions-arm.c`.

## Risks
- Thumb instructions are explicitly unsupported, so mixed ARM/Thumb user binaries need other handling paths.
- Correct condition-code preservation in the breakpoint opcode is critical; mismatches could probe the wrong execution cases.
- XOL correctness depends on trap number bookkeeping and cache flushing in copied slots; mistakes would surface as hard-to-debug user crashes.

## Test/build signals
- Builds into `core.o` when `CONFIG_UPROBES` is enabled.
- Positive runtime signals include successful ARM-mode uprobe insertion, conditional instruction handling, and uretprobe return hijacking.
- Likely failure signals are `-EINVAL` from analysis, trap loops, or wrong `PC` progression after XOL execution.

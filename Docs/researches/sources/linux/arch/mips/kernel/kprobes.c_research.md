# Research: sources/linux/arch/mips/kernel/kprobes.c

## Purpose
This file implements MIPS architecture support for kprobes and kretprobes. It validates probe sites, inserts breakpoint instructions, single-steps copied instructions from out-of-line slots, emulates branch delay-slot behavior, and provides the return trampoline used by kretprobes.

## Important APIs/Data Structures
- Per-CPU state lives in `current_kprobe` and `kprobe_ctlblk`.
- `breakpoint_insn` and `breakpoint2_insn` are the architecture trap opcodes for probe hit and single-step completion.
- Public arch hooks include `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `arch_prepare_kretprobe()`, and `arch_init_kprobes()`.
- Internal helpers `prepare_singlestep()`, `resume_execution()`, and `evaluate_branch_instruction()` manage delay-slot-sensitive control flow.

## Control Flow
- Probe registration uses `arch_prepare_kprobe()` to reject unsupported instructions such as `ll/sc`, branch delay slots, and compact branches, then allocates an instruction slot and copies the executable instruction or delay-slot body.
- Arming replaces the original instruction with `breakpoint_insn`; hits enter via the die notifier path into `kprobe_handler()`.
- `kprobe_handler()` handles recursion, runs optional pre-handlers, disables interrupts in the probed context, and redirects execution to the copied instruction slot.
- Completion traps reach `post_kprobe_handler()`, which runs post-handlers, restores EPC/status, and unwinds nested-probe state; kretprobes redirect `ra` to `__kretprobe_trampoline`.

## Dependencies
- Uses generic kprobe infrastructure from `<linux/kprobes.h>` plus MIPS branch-analysis helpers from `<asm/branch.h>` and `probes-common.h`.
- Ties into the architecture die notifier path through `kprobe_exceptions_notify()`.

## Integration Points
- Works with the core kprobe registration framework and with generic kretprobe handling through `__kretprobe_trampoline_handler()`.
- Must coexist cleanly with normal breakpoint traps and with KGDB/KGDB notifier consumers.

## Risks
- MIPS delay-slot semantics make probe emulation far more delicate than a plain single-step architecture.
- The code intentionally refuses several instruction classes because probing them safely is difficult; bypassing those checks would likely corrupt execution.
- Nested probe handling relies on precise per-CPU state restoration.

## Test/Build Signals
- Good runtime signals are successful insertion/removal of probes, correct pre/post handler firing, safe branch-probe behavior, and working kretprobe return interception.
- Page-fault behavior while probing is also explicitly handled and should be exercised.

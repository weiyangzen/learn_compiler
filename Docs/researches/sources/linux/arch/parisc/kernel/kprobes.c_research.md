# Research: sources/linux/arch/parisc/kernel/kprobes.c

## Purpose
`kprobes.c` implements breakpoint-based kprobes and kretprobes for PA-RISC. It prepares out-of-line instruction slots, handles probe hits and single-step completion, and supplies the return-trampoline plumbing used by kretprobes.

## Important APIs/data structures
- Per-CPU state:
  - `current_kprobe`
  - `kprobe_ctlblk`
- Probe lifecycle:
  - `arch_prepare_kprobe()`
  - `arch_remove_kprobe()`
  - `arch_arm_kprobe()`
  - `arch_disarm_kprobe()`
- Trap handlers:
  - `parisc_kprobe_break_handler()`
  - `parisc_kprobe_ss_handler()`
- Kretprobe support:
  - `__kretprobe_trampoline()`
  - `trampoline_p`
  - `arch_kretprobe_fixup_return()`
  - `arch_prepare_kretprobe()`
  - `arch_trampoline_kprobe()`
  - `arch_init_kprobes()`

## Control flow
- `arch_prepare_kprobe()` validates 4-byte alignment, allocates an instruction slot, copies the original instruction, appends the second-stage break instruction, and flushes the slot.
- `arch_arm_kprobe()` patches the original site with `PARISC_KPROBES_BREAK_INSN`; `arch_disarm_kprobe()` restores `p->opcode`.
- On first trap, `parisc_kprobe_break_handler()`:
  - disables preemption
  - resolves the `kprobe` from `regs->iaoq[0]`
  - handles recursive hits by saving prior probe state and single-stepping without invoking handlers
  - otherwise marks the current probe active, runs the pre-handler, and if it returns 0 redirects execution to the out-of-line slot for single stepping
- `parisc_kprobe_ss_handler()` recognizes completion at `ainsn.insn + 4`, restores nested-probe state if needed, optionally runs the post-handler, and reconstructs `regs->iaoq[]` differently for absolute branch opcodes versus normal flow.
- Kretprobes replace `%gr2` return addresses with `trampoline_p.addr`; the trampoline probe handler delegates to `__kretprobe_trampoline_handler()`.

## Dependencies
- Generic kprobes core and per-CPU support.
- PA-RISC text patching and instruction-slot helpers (`get_insn_slot()`, `free_insn_slot()`, `flush_insn_slot()`, `patch_text()`).
- Function descriptor dereferencing for the trampoline on 64-bit.

## Integration points
- Breakpoint traps in the arch trap code must call `parisc_kprobe_break_handler()` / `parisc_kprobe_ss_handler()`.
- `arch_init_kprobes()` registers the trampoline probe during boot/init.
- Ftrace-based probes are handled separately in `ftrace.c`; this file covers the classic breakpoint path.

## Risks
- Instruction-queue reconstruction after single-step is architecture-specific and especially subtle for branch instructions.
- Recursive probe handling depends on `kprobe_ctlblk` bookkeeping; bugs there can corrupt nested probe state.
- Return probing rewrites `%gr2`, so any ABI changes around return-pointer handling would break kretprobes.

## Test/build signals
- Runtime signals are successful probe insertion/removal, correct pre/post handler behavior, and working kretprobes.
- The file uses explicit alignment checks and instruction-slot allocation failure paths, but most validation is dynamic.
- Interaction testing with branches and recursive probe scenarios is especially important.

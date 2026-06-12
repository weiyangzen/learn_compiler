# Research: sources/linux/arch/s390/include/asm/kprobes.h

## Purpose
Defines the s390 architecture-specific pieces of kprobes and kretprobes, including breakpoint encoding, instruction metadata, and per-CPU control blocks.

## Important APIs/data structures
Key items are `BREAKPOINT_INSTRUCTION`, fixup flags such as `FIXUP_PSW_NORMAL`, helper declarations `probe_is_prohibited_opcode()`, `probe_get_fixup_type()`, and `probe_is_insn_relative_long()`, plus `struct arch_specific_insn`, `struct prev_kprobe`, and `struct kprobe_ctlblk`.

## Control flow
At runtime, a probed instruction is replaced by the architecture breakpoint opcode, the trap handler consults fixup-type helpers and per-CPU control state, and faults are routed through `kprobe_fault_handler()`. The header also constrains maximum instruction size and stack space required for emulation.

## Dependencies
Depends on generic kprobes, control-register state, ptrace types, per-CPU storage, and task-stack helpers when `CONFIG_KPROBES` is enabled.

## Integration points
Used by the generic kprobes core, s390 trap handling, and any ftrace-assisted probing path that needs to understand instruction size or branch-fixup rules.

## Risks
Instruction emulation and fixup classification are architecture-sensitive. If a relative instruction, branch-not-taken case, or return-register fixup is misclassified, the probed function can resume at the wrong PSW or register state.

## Test/build signals
Signals come from kprobe insertion/removal, kretprobe operation, and probe fault handling on real s390 instruction mixes. The empty `flush_insn_slot()` indicates the architecture relies on other instruction-cache guarantees.

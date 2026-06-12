# Research: sources/linux/arch/parisc/include/asm/kprobes.h

## Purpose
Architecture contract for PARISC kprobes, including instruction-slot sizing and probe metadata expectations.

## Important APIs/Data Structures
Named structures: `struct kprobe`, `struct arch_specific_insn`, `struct prev_kprobe`, `struct kprobe_ctlblk`. Typedefs/aliases: `kprobe_opcode_t`. Defined inline/local routines: `kprobe_fault_handler`. Important macros/constants: `PARISC_KPROBES_BREAK_INSN`, `PARISC_KPROBES_BREAK_INSN2`, `MAX_INSN_SIZE`, `flush_insn_slot`, `kretprobe_blacklist_size`.

## Control Flow
The generic kprobes core uses these definitions to decide how to plant, single-step, and recover from probes on PARISC instructions.

## Dependencies
Direct include dependencies: `asm-generic/kprobes.h`, `linux/types.h`, `linux/ptrace.h`, `linux/notifier.h`. Behavior/layout depends on config guards such as `CONFIG_KPROBES`.

## Integration Points
Tied to trap handling, instruction decoding, and kernel instrumentation features.

## Risks
Probe-slot or instruction-size mistakes can corrupt execution in instrumented code paths.

## Test/Build Signals
Signals are successful `CONFIG_KPROBES` builds and working probe insertion/removal on representative functions.

# Research: sources/linux/arch/sparc/include/asm/kprobes.h

## Purpose
Defines SPARC64 kprobes breakpoint opcodes, per-probe/per-CPU bookkeeping, and trap entry points.

## Important APIs/Data Structures
- Breakpoint instruction encodings `BREAKPOINT_INSTRUCTION` and `_2`.
- `kprobe_opcode_t`, `MAX_INSN_SIZE`, `flush_insn_slot`, and `__kretprobe_trampoline`.
- `struct arch_specific_insn`, `struct prev_kprobe`, and `struct kprobe_ctlblk`.
- Trap/fault handlers `kprobe_fault_handler()` and `kprobe_trap()`.

## Control Flow
Kprobes copies the original instruction into `arch_specific_insn`, patches a trap instruction into live text, and then trap handling uses the control block to emulate or single-step while preserving original `%tnpc`/PIL state.

## Dependencies
- Builds only with `CONFIG_KPROBES`.
- Includes generic kprobes plus percpu/type support.

## Integration Points
Dynamic instrumentation, return probes, and debug trap handling on SPARC64 use these definitions directly.

## Risks
Instruction patching and trap-state restoration are architecture-sensitive. Losing the original `%tnpc` or PIL state would destabilize the probed path.

## Test/Build Signals
Build signal is successful kprobes configuration on SPARC64. Runtime signals are probe hit handling, safe instruction-slot flushing, and correct kretprobe trampoline behavior.

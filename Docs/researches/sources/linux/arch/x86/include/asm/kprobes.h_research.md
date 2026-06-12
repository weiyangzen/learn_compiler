# Research: sources/linux/arch/x86/include/asm/kprobes.h

## Purpose
Defines the x86 kprobes architecture state, optimized-probe templates, per-CPU control blocks, and the key trap handlers used by the kprobes core.

## Important APIs/Data Structures
- Exported or inline routines: `arch_remove_kprobe`, `kprobe_fault_handler`, `kprobe_int3_handler`, `kprobe_debug_handler`
- Key data structures: structs `pt_regs`, `kprobe`, `arch_specific_insn`, `<anonymous>`, `arch_optimized_insn`, `prev_kprobe`, `kprobe_ctlblk`.
- Important macros/constants: `_ASM_X86_KPROBES_H`, `__ARCH_WANT_KPROBES_INSN_SLOT`, `MAX_STACK_SIZE`, `CUR_STACK_SIZE`, `MIN_STACK_SIZE`, `flush_insn_slot`, `MAX_OPTIMIZED_LENGTH`, `MAX_OPTINSN_SIZE`

## Control Flow
Probe setup records the original instruction in `arch_specific_insn`, optionally prepares optimized detours, runtime traps land in the fault/int3 handlers, and per-CPU `kprobe_ctlblk` tracks nesting and saved flags.

## Dependencies
- Direct includes: `<asm-generic/kprobes.h>`, `<linux/types.h>`, `<linux/ptrace.h>`, `<linux/percpu.h>`, `<asm/text-patching.h>`, `<asm/insn.h>`.
- Build signal from the file itself: approximately 123 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by the generic kprobes subsystem, text patching, instruction decoding, and trap handling to manage software probes on x86.

## Risks
Kprobes modifies live instructions and emulates or detours control flow. Any mismatch between copied instructions, boostability, or trap handling can crash arbitrary probed code paths.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

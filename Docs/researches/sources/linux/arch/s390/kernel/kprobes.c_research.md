# Research: sources/linux/arch/s390/kernel/kprobes.c

## Purpose
Implements the s390 kprobes backend: probe placement checks, instruction copying/patching, single-step emulation with PER, exception handling, and notifier integration.

## Important APIs/Data Structures
- Per-CPU state: `current_kprobe` and `kprobe_ctlblk`.
- Text helpers: `alloc_insn_page()`, `copy_instruction()`, `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `arch_remove_kprobe()`.
- Single-step helpers: `enable_singlestep()`, `disable_singlestep()`, `push_kprobe()`, `pop_kprobe()`, `kprobe_reenter_check()`.
- Trap/fault integration: `kprobe_handler()`, `post_kprobe_handler()`, `kprobe_trap_handler()`, `kprobe_fault_handler()`, `kprobe_exceptions_notify()`.
- Init hooks: `arch_init_kprobes()`, `arch_populate_kprobe_blacklist()`, `arch_trampoline_kprobe()`.
- `struct swap_insn_args` and `kretprobe_blacklist[]` support patching and return-probe policy.

## Control Flow
- `arch_prepare_kprobe()` first verifies that the target address is on a real instruction boundary and not a prohibited opcode, then allocates an executable instruction slot and copies the original instruction there, rewriting PC-relative displacements if needed.
- Arming/disarming replaces the original instruction with the breakpoint opcode or restores the saved opcode; on newer CPUs it uses direct text pokes plus sync, otherwise `stop_machine_cpuslocked()` for global safety.
- Trap handling marks the current probe active, optionally runs the probe pre-handler, enables PER single-step over the copied instruction, and later resumes execution while restoring control-register state.
- Fault and notifier paths decide whether a trap belongs to kprobes, nested probes, or unrelated faults, and maintain missed-probe counts where required.

## Dependencies
- Depends on executable memory allocation, text patching, disassembler helpers, exception tables, notifier paths, and low-level PER control-register manipulation.
- Includes `entry.h` because probe exceptions are interleaved with the architecture entry path.

## Integration Points
- Generic kprobes core calls these architecture hooks for probe lifecycle and exception handling.
- Ftrace-based probes can bypass instruction-slot use through the companion logic in `ftrace.c`.
- The exception notifier ties kprobes into program-check handling.

## Risks
- Instruction-boundary validation is architecture-specific and critical; probing the middle of a variable-length instruction would corrupt execution.
- PC-relative instructions require copied displacement fixups; missing a case would single-step the wrong target.
- The split between direct text poking and `stop_machine` depends on CPU capability and must match what the hardware guarantees.
- Nested/reentered probes are only supported in constrained states; mistakes here usually produce recursion corruption rather than clean failure.

## Test/Build Signals
- Runtime validation comes from setting probes on ordinary instructions, PC-relative instructions, and exception paths.
- Build-time coverage is mostly through generic kprobes integration and `NOKPROBE_SYMBOL` annotations.
- No local tests exist; bugs typically show up as impossible traps, hangs in single-step handling, or corrupted control-register state.

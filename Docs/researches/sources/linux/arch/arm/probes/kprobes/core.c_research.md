# Research: sources/linux/arch/arm/probes/kprobes/core.c

## Purpose
This file is the ARM architecture backend for kprobes and kretprobes. It prepares probes by decoding target instructions, installs and removes breakpoint encodings, handles undefined-instruction traps, drives single-step emulation/simulation, manages per-CPU current-probe state, and wires the architecture into the generic kprobes lifecycle.

## Important APIs/Data Structures
- `arch_prepare_kprobe()` decodes the target instruction, allocates an instruction slot when needed, and rejects unsupported or stack-unsafe probes.
- `arch_arm_kprobe()`, `arch_disarm_kprobe()`, and `arch_remove_kprobe()` install, remove, and clean up architecture-specific probe state.
- `kprobes_remove_breakpoint()` wraps text patching in `stop_machine_cpuslocked()` to avoid SMP races.
- `kprobe_handler()` is the central trap handler that locates the active probe, checks condition codes, handles recursion, runs pre/post handlers, and executes the probed instruction.
- `kprobe_fault_handler()` repairs state if the single-stepped instruction faults.
- `__kretprobe_trampoline`, `trampoline_handler()`, and `arch_prepare_kretprobe()` implement return-probe redirection.
- Undef hooks `kprobes_thumb16_break_hook`, `kprobes_thumb32_break_hook`, or `kprobes_arm_break_hook` route reserved undefined instructions to `kprobe_trap_handler()`.

## Control Flow
Probe installation starts in `arch_prepare_kprobe()`. The function determines ARM vs Thumb mode, fetches the instruction, selects the matching decoder/action/checker set, and calls the ISA-specific decode frontend. If decoding yields `INSN_GOOD`, it allocates an instruction slot, copies the prepared slot contents, flushes I-cache, and stores the callable `insn_fn` pointer. It then rejects instructions with unknown or excessive stack use.

At runtime, `arch_arm_kprobe()` patches the target instruction with a reserved undefined instruction, preserving condition bits for ARM probes. When that breakpoint traps, `kprobe_trap_handler()` disables interrupts and calls `kprobe_handler()`.

`kprobe_handler()` finds the probe by faulting PC, skips it if the condition code fails, handles nested probe cases, or runs the normal probe flow:
1. mark the probe current on this CPU
2. run the user pre-handler
3. single-step or simulate the original instruction through `ainsn.insn_singlestep`
4. run the optional post-handler
5. clear current probe state

Return probes use `arch_prepare_kretprobe()` to replace LR with `__kretprobe_trampoline`, which reconstructs a `pt_regs`-like frame and forwards to the generic return-probe handler.

## Dependencies
- ISA-specific decoders and decode tables from `decode-arm.h` and `decode-thumb.h`.
- Shared action/checker tables from `core.h`, `actions-*.c`, and `checkers-*.c`.
- ARM trap, patching, cacheflush, and section helpers.
- Generic kprobe/kretprobe core infrastructure from Linux.

## Integration Points
- `decode.c` and the ISA-specific decode headers supply the preparation-time decode engine.
- `actions-arm.c`, `actions-thumb.c`, and `actions-common.c` provide the single-step handlers recorded in `struct arch_probes_insn`.
- `opt-arm.c` layers optimized probe installation on top of the preparation path documented here.
- `test-core.c` exercises API-level registration, breakpoint handling, and simulation correctness against this backend.

## Risks
- The file relies on strict interrupt and recursion handling. Mishandling `current_kprobe` or `kprobe_status` can corrupt nested probe recovery.
- Thumb mode uses address bit 0 as a probe lookup hint; any inconsistency in masking or restoring that bit can misidentify probes.
- Breakpoint removal must stay synchronized across CPUs. The `stop_machine` path is correctness-critical.
- Stack-safety rejection is only as good as checker metadata. If a checker underestimates stack use, exception-entry code could be endangered.

## Test/Build Signals
- `test-core.c` directly validates `register_kprobe`, `register_kretprobe`, single-step behavior, and post-unregister behavior against this file.
- `arch_init_kprobes()` calls `arm_probes_decode_init()`, so successful initialization depends on the decoder support and trap-hook registration being linked correctly.

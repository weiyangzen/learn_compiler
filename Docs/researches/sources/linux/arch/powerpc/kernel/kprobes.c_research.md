# Research: sources/linux/arch/powerpc/kernel/kprobes.c

## Purpose
Implements the PowerPC architecture backend for kprobes and kretprobes. The file validates probe placement, installs breakpoint instructions, emulates or single-steps the displaced instruction, and unwinds probe state after debug exceptions.

## Important APIs/Data Structures
Key per-CPU state is `current_kprobe` plus `struct kprobe_ctlblk`, which tracks the active probe, saved MSR state, and nested-probe context. Main entry points are `arch_prepare_kprobe`, `arch_arm_kprobe`, `arch_disarm_kprobe`, `kprobe_handler`, `kprobe_post_handler`, `kprobe_fault_handler`, and `arch_trampoline_kprobe`. Probe address helpers such as `kprobe_lookup_name` and `arch_adjust_kprobe_addr` contain ABI-specific symbol and function-entry handling for PPC64 ABIv1/ABIv2 and ftrace-based probes.

## Control Flow
Registration starts in `arch_prepare_kprobe`, which rejects unaligned addresses, non-single-step-able instructions, and second halves of prefixed instructions, then allocates an instruction slot and copies the original instruction. At runtime `kprobe_handler` resolves the probe from `regs->nip`, handles recursion, runs the pre-handler, and prefers `emulate_step()` for boostable instructions before falling back to temporary single-step execution from the copied slot. `kprobe_post_handler` confirms the single-step completion point, runs the post-handler, restores the instruction pointer to the original stream, and reenables normal execution. `kprobe_fault_handler` repairs faults during single-step or consults exception tables for faults in handler context.

## Dependencies
The implementation depends on generic kprobes infrastructure plus PowerPC-specific instruction helpers from `asm/inst.h`, software single-step support from `asm/sstep.h`, instruction patching from `asm/text-patching.h`, cache maintenance, exception tables, and executable instruction-slot allocation. It also depends on kallsyms and optional ftrace integration to resolve true function entry points.

## Integration Points
This code is invoked from the PowerPC debug/trap path when breakpoint instructions fire. It integrates with ftrace-backed probes, live kernel text patching, exception-table fixups, and the architecture rethook trampoline symbol. The handler also relies on per-CPU PACA-backed execution context indirectly via the generic per-CPU facilities and register helpers.

## Risks
The main correctness risks are around prefixed instructions, nested probe hits, and restoring MSR trace bits correctly after emulation or faults. Any mismatch between the copied instruction, emulation result, and the resumed NIP can corrupt control flow. Symbol lookup differences across PPC64 ABIs also make entry-point selection fragile for function probes.

## Test/Build Signals
Build-time activation depends on `CONFIG_KPROBES` and architecture single-step support, with optional paths for `CONFIG_KPROBES_ON_FTRACE` and PPC64 ABI variants. Runtime signals include successful probe registration, breakpoint traps being consumed by `kprobe_handler`, and post-handler execution without leaving stray `MSR_SINGLESTEP` state. Failures usually surface as registration rejections, unexpected BUGs in `try_to_emulate`, or debug-path crashes around probe sites.

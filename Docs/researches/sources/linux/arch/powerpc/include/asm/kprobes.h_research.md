# Research: sources/linux/arch/powerpc/include/asm/kprobes.h

## Purpose
Provides the PowerPC architecture contract for kprobes and optimized kprobes. It defines the per-probe/per-CPU bookkeeping and publishes the trap handlers and detour-template symbols that the implementation uses.

## Important APIs/Data Structures
Key types are `kprobe_opcode_t`, `struct arch_specific_insn`, `struct prev_kprobe`, `struct kprobe_ctlblk`, and `struct arch_optimized_insn`. Important entry points are `kprobe_fault_handler()`, `kprobe_handler()`, `kprobe_post_handler()`, `arch_remove_kprobe()`, plus the extern detour template labels such as `optprobe_template_entry` and `optprobe_template_end`.

## Control Flow
At build time the header switches between full definitions and stubbed no-op handlers based on `CONFIG_KPROBES`. At runtime the intended flow is trap entry into `kprobe_handler()`, optional detour/optimized execution using copied instruction storage, and cleanup or recovery through `kprobe_post_handler()` or `kprobe_fault_handler()`.

## Dependencies
Dependencies include generic kprobes headers, PowerPC probe decoding in `<asm/probes.h>`, text patching support, module support, and `pt_regs`. The optimized-probe path also depends on assembly-provided template symbols.

## Integration Points
This file bridges generic kprobes core logic with PowerPC instruction semantics, trap handling, and module text patching. It also integrates with per-CPU state via `kprobe_ctlblk` and with return-probe infrastructure through `__kretprobe_trampoline()`.

## Risks
The biggest risks are incorrect assumptions about instruction size/emulatability and stale detour-template expectations. A mismatch between copied instructions, trap MSR handling, and PowerPC branch semantics can corrupt control flow very quickly.

## Test/Build Signals
Relevant build signals are `CONFIG_KPROBES` and optimized-kprobe support on PowerPC. Good runtime signals include probe insertion/removal tests, single-step/emulation coverage, and fault-path validation on both module and core kernel text.

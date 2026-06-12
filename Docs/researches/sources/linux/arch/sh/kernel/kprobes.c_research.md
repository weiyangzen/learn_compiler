# Research: sources/linux/arch/sh/kernel/kprobes.c

## Purpose
SH kprobes implementation, including probe insertion, delay-slot aware single-step emulation, and kretprobe trampoline support.

## Important APIs/Data Structures
- Key functions: `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `arch_trampoline_kprobe()`, `kprobe_handle_illslot()`, `arch_remove_kprobe()`, `save_previous_kprobe()`, `restore_previous_kprobe()`

## Control Flow
arch_prepare_kprobe() validates and copies the original instruction. Arm/disarm helpers patch the instruction stream and flush icache. kprobe_handler() is the main trap-time state machine: it detects reentry, invokes pre-handlers, arranges single-step emulation by temporarily arming follow-on probes for branch/delay-slot cases, and later post_kprobe_handler() restores state. arch_init_kprobes() registers the trampoline probe.

## Dependencies
- Included headers indicate dependencies on `linux/kprobes.h`, `linux/extable.h`, `linux/ptrace.h`, `linux/preempt.h`, `linux/kdebug.h`, `linux/slab.h`, `asm/cacheflush.h`, `linux/uaccess.h`.

## Integration Points
Works with the generic kprobes core, instruction decoder helpers/macros, cache flushing, and the SH exception notifier chain. It also overlaps conceptually with hw breakpoints and ftrace instrumentation but operates by text patching.

## Risks
Delay slots and branch forms make SH kprobes much trickier than simple trap-and-step architectures. The code handles nested probes, bad slots, and temporary probes manually; regressions can corrupt control flow or deadlock in exception context.

## Test/Build Signals
- Build signals include successful registration of the kretprobe trampoline. Runtime signals are correct pre/post-handler execution, safe probing of branch-heavy code, and graceful handling of illegal delay-slot placements.

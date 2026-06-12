# Research: sources/linux/arch/sh/include/asm/kprobes.h

## Purpose
Declares SH kprobes instruction-slot and single-step metadata used by dynamic instrumentation.

## Important APIs/Data Structures
- Primary callable routines include `arch_remove_kprobe`, `__kretprobe_trampoline`, `kprobe_fault_handler`, `kprobe_handle_illslot`.
- Key data structures or typed layouts include `struct arch_specific_insn`, `struct prev_kprobe`, `struct kprobe_ctlblk`.
- Important macros and constants include `__ASM_SH_KPROBES_H`, `BREAKPOINT_INSTRUCTION`, `MAX_INSN_SIZE`, `MAX_STACK_SIZE`, `MIN_STACK_SIZE(ADDR)`, `flush_insn_slot(p)`, `kretprobe_blacklist_size`, `kprobe_handle_illslot(pc)`.
- Direct include dependencies visible in the file are `<asm-generic/kprobes.h>`, `<linux/types.h>`, `<linux/ptrace.h>`.

## Control Flow
- The file's executable flow is concentrated in `arch_remove_kprobe`, `__kretprobe_trampoline`, `kprobe_fault_handler`, `kprobe_handle_illslot`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<asm-generic/kprobes.h>`, `<linux/types.h>`, `<linux/ptrace.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_KPROBES`.
- Cross-file linkage is visible through extern declarations like `kprobe_fault_handler`, `kprobe_handle_illslot`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `arch_remove_kprobe`, `__kretprobe_trampoline`, `kprobe_fault_handler`, `kprobe_handle_illslot`.
- File shape signal: this header is 55 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.

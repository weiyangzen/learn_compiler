# Research: sources/linux/arch/riscv/include/asm/kprobes.h

## Purpose
This header provides debugging, tracing, and trap support for the RISC-V Linux port, with its visible interface centered on `kprobe_breakpoint_handler`, `kprobe_single_step_handler`, `arch_remove_kprobe`, `kprobe_fault_handler`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kprobe_breakpoint_handler`, `kprobe_single_step_handler`, `arch_remove_kprobe`, `kprobe_fault_handler`.
- Important data shapes include structs `struct prev_kprobe`, `struct kprobe`, `struct kprobe_ctlblk`, `struct pt_regs`.
- Notable macros/constants: `_ASM_RISCV_KPROBES_H`, `__ARCH_WANT_KPROBES_INSN_SLOT`, `MAX_INSN_SIZE`, `flush_insn_slot`, `kretprobe_blacklist_size`.

## Control Flow
This file exposes behavior through helpers such as `kprobe_breakpoint_handler`, `kprobe_single_step_handler`, `arch_remove_kprobe`, `kprobe_fault_handler`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_KPROBES_H, ifdef  CONFIG_KPROBES.

## Dependencies
- Direct includes: `asm-generic/kprobes.h`, `linux/types.h`, `linux/ptrace.h`, `linux/percpu.h`, `asm/probes.h`.
- Important build-time gates: `CONFIG_KPROBES`.

## Integration Points
Integration happens through callers of `kprobe_breakpoint_handler`, `kprobe_single_step_handler`, `arch_remove_kprobe`, `kprobe_fault_handler`; neighbor headers such as `asm-generic/kprobes.h`, `linux/types.h`, `linux/ptrace.h`, `linux/percpu.h`, `asm/probes.h`; type contracts like `struct prev_kprobe`, `struct kprobe`, `struct kprobe_ctlblk`, `struct pt_regs`. In practice this places the file inside the RISC-V debugging, tracing, and trap support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_KPROBES`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kprobe_breakpoint_handler`, `kprobe_single_step_handler`, `arch_remove_kprobe`, `kprobe_fault_handler`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.

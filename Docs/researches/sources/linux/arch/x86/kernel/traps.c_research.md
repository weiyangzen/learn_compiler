# Research: sources/linux/arch/x86/kernel/traps.c

## Purpose
Implements the bulk of x86 exception and trap handling, from common trap-to-signal translation through architecture-specific handlers for invalid opcode, general protection, debug, FPU, double fault, device-not-available, virtualization exception, and trap-table initialization.

## Important APIs and Data Structures
- Core helpers: `do_trap_no_signal()`, `do_trap()`, `do_error_trap()`, and `show_signal()`.
- Exception entries include `exc_invalid_op`, `exc_general_protection`, `exc_debug`, `exc_double_fault`, `exc_device_not_available`, and many others.
- `handle_bug()` and `decode_bug()` decode UD1/UD2-based in-kernel pseudo-instructions for WARN, BUG, UBSAN, CFI, and static-call related cases.
- `debug_read_reset_dr6()`, `exc_debug_kernel()`, and `exc_debug_user()` manage debug-register state.

## Control Flow
Most synchronous faults reach `do_error_trap()`, which first offers notifier handling, then enables interrupts as appropriate and funnels into `do_trap()` to either fix up the fault, deliver a signal, or kill the task. Special cases branch early: `exc_invalid_op` checks for in-kernel BUG/WARN encodings before normal trap entry, `exc_general_protection` tries user-space fixups (IOPL emulation, vdso, UMIP, vsyscall, ENQCMD PASID activation) before forcing `SIGSEGV`, and kernel #GP attempts instruction-based address diagnosis before dying. Debug handling splits cleanly between user and kernel context, carefully resetting DR6 and managing block-step semantics. Double fault, device-not-available, XFD, TDX virtualization exceptions, and espfix/iret repair paths each carry dedicated entry logic. `trap_init()` finally wires up CPU entry areas, SEV-ES VC handling, TSS/IST state, IDT traps, and per-CPU initialization.

## Dependencies
This file depends on almost every low-level x86 execution subsystem: IDT/FRED entry macros, notifier chains, kprobes/kgdb/uprobes, vdso and vsyscall fixups, FPU and XSTATE code, VM86 support, text patching, CFI/UBSAN, TDX/SEV guest handling, and stack/unwind helpers.

## Integration Points
It is the architecture fault hub. Signal delivery code reads the saved `trap_nr` and `error_code`; static call and WARN machinery rely on its bug decoding; ptrace/debug logic depends on its #DB handling; entry setup depends on `trap_init()`.

## Risks
Exception-entry code is security-critical and order-sensitive. Small changes can break user-visible signal ABI, trap fixups, nested exception safety, or kernel exploit mitigations. The file contains many context-specific invariants around IRQ state, IST/entry stacks, notifier timing, and whether faults occur in user, kernel, NMI, or syscall-gap contexts.

## Test/Build Signals
Signals include correct delivery of hardware faults as user signals, stable kernel BUG/WARN reporting, working ptrace/debug exceptions, successful SEV/TDX guest exception handling, and clean boot through `trap_init()`. Coverage depends on many configs, notably `CONFIG_X86_64`, `CONFIG_X86_FRED`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_KPROBES`, `CONFIG_KGDB`, and FPU/XSTATE options.

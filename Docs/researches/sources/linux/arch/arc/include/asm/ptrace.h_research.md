# Research: sources/linux/arch/arc/include/asm/ptrace.h

## Purpose
Defines the in-kernel ARC register-save format used by trap/interrupt entry code, ptrace helpers, and syscall tracing.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file chooses distinct `pt_regs` layouts for ARCompact and ARCv2, then layers helper predicates such as `user_mode()`, `in_syscall()`, and `current_pt_regs()` over those layouts.

## Dependencies
- Includes: <uapi/asm/ptrace.h>, <linux/compiler.h>

## Integration Points
Referenced by low-level assembly entry paths, ptrace/regset code, signal frame save/restore, syscall introspection, and debuggers. `callee_regs` also bridges kernel stack state with tracing and unwinding.

## Risks
This is ABI-like inside the kernel: offsets must match assembly saves, `asm-offsets.c`, and user-reg translation code. Silent layout drift causes catastrophic debugging or return-path failures.

## Test/Build Signals
Tested indirectly by interrupts, syscalls, ptrace, kgdb, kprobes, and signal delivery; offset mismatches generally surface as boot or trap breakage.

# Research: sources/linux/arch/sparc/include/uapi/asm/ptrace.h

## Purpose
Defines SPARC ptrace-visible register, stack-frame, and register-window layouts for both 32-bit and 64-bit ABIs, plus many offset constants for assembly.

## Important APIs/Data Structures
- `struct pt_regs`, `struct pt_regs32`, `struct reg_window`, `struct reg_window32`, `struct sparc_stackf`, `struct sparc_stackf32`, and `struct sparc_trapf` are the key state layouts.
- Macros such as `TRACEREG_SZ`, `STACKFRAME_SZ`, `PT_*`, `RW_*`, and `SF_*` define byte offsets used in assembly and ptrace code.
- `PT_REGS_MAGIC` on 64-bit frames tags trap entries for unwinding/debugging.
- The exported ptrace op numbers include `PTRACE_GETREGS`, `PTRACE_SETREGS`, `PTRACE_GETFPREGS`, and related SPARC-specific commands.

## Control Flow
Trap handlers and ptrace code save CPU state into these layouts; signal and unwinder code later interprets or reconstructs that state. The header supports both C consumers and assembly consumers by exposing structure definitions and explicit offsets.

## Dependencies
Depends on `<asm/pstate.h>` or `<asm/psr.h>` depending on ABI and on `<linux/types.h>` for integer types.

## Integration Points
Central integration point for entry/trap assembly, ptrace implementation, signal handling, and helper macro headers like `winmacro.h` and `visasm.h`.

## Risks
Extremely high layout sensitivity. These definitions sit at the boundary between live hardware state, assembly offsets, and user-visible ptrace ABI. Any mismatch can corrupt unwinding, signal delivery, or debugger-visible register state.

## Test/Build Signals
Build signal is successful assembly/C compilation of trap, signal, and ptrace code. Runtime validation comes from working debugging, signal return, and context-switch/trap paths.

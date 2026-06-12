# Research: sources/linux/arch/arm64/include/asm/kgdb.h

## Purpose
Defines the arm64 KGDB breakpoint hooks and the AArch64 GDB remote-protocol register layout contract, including the deliberate 32-bit PSTATE encoding used for protocol compatibility.

## Important APIs/Data Structures
Key interfaces are `arch_kgdb_breakpoint()`, `kgdb_handle_bus_error()`, `kgdb_brk_handler()`, `kgdb_compiled_brk_handler()`, optional `kgdb_single_step_handler()`, and the layout constants `_GP_REGS`, `_FP_REGS`, `_EXTRA_REGS`, `DBG_MAX_REG_NUM`, `BUFMAX`, and `NUMREGBYTES`.

## Control Flow
The live code path is straightforward: `arch_kgdb_breakpoint()` emits a `brk` instruction with the compiled KGDB immediate, and `kgdb_single_step_handler()` either routes to the real implementation or returns `DBG_HOOK_ERROR` when KGDB is disabled. The bulk of the file documents why the remote packet layout allocates only 32 bits for PSTATE even though the kernel tracks more state internally.

## Dependencies
Depends on `linux/ptrace.h`, debug monitor definitions, `struct pt_regs`, and KGDB Kconfig. The protocol sizing is tightly coupled to user-space GDB expectations.

## Integration Points
Integrated with the debug-monitors exception handlers, generic KGDB core, and remote debugger packet marshaling code that must use the exact register count and byte size defined here.

## Risks
Changing register counts or the PSTATE encoding silently breaks debugger interoperability. Breakpoint and single-step handlers also sit on exception-entry paths, so mistakes can strand the kernel in recursive debug traps.

## Test/Build Signals
Relevant signals are `CONFIG_KGDB` builds, successful break-in via a remote debugger, correct single-step behavior, and absence of `'g' packet reply is too long` or register-description mismatches in GDB sessions.

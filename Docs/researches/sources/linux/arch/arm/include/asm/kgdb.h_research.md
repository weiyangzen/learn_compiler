# Research: sources/linux/arch/arm/include/asm/kgdb.h

## Purpose
ARM KGDB support GDB assumes that we're a user process being debugged, so

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arch_kgdb_breakpoint`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ARM_KGDB_H__`, `BREAK_INSTR_SIZE`, `GDB_BREAKINST`, `KGDB_BREAKINST`, `KGDB_COMPILED_BREAK`, `CACHE_FLUSH_IS_SAFE`, `_GP_REGS`, `_FP_REGS`, and 25 more.
- Extern symbols referenced or declared here include `kgdb_fault_expected`, `kgdb_handle_bus_error`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `arch_kgdb_breakpoint` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/ptrace.h`, `asm/opcodes.h`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `kgdb_fault_expected`, `kgdb_handle_bus_error`, `arch_kgdb_breakpoint`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ARM_KGDB_H__` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.

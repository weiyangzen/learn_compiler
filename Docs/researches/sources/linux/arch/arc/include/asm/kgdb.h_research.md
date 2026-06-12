# Research: sources/linux/arch/arc/include/asm/kgdb.h

## Purpose
Declares the ARC architecture interface built around `arc_linux_regnums`, `arch_kgdb_breakpoint`, `__ARC_KGDB_H__`, and `GDB_MAX_REGS`.

## Important APIs/Data Structures
- Data structures such as `struct arc_linux_regnums`: describe hardware state or architecture-owned metadata layouts.
- Inline or declared helpers such as `arch_kgdb_breakpoint`: entry points consumed by ARC low-level code.
- Macros/constants such as `__ARC_KGDB_H__`, `GDB_MAX_REGS`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, `NUMREGBYTES`, and `BUFMAX`: compile-time contract exported by this header.
- Included headers `asm/ptrace.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_KGDB` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/ptrace.h`.
- Configuration coupling: `CONFIG_KGDB`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `struct arc_linux_regnums`, `arch_kgdb_breakpoint`, `__ARC_KGDB_H__`, `GDB_MAX_REGS`, and `BREAK_INSTR_SIZE`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_KGDB`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.

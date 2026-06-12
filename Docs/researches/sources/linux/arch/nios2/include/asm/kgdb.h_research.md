# Research: sources/linux/arch/nios2/include/asm/kgdb.h

## Purpose
This header provides KGDB register numbering, packet sizing, and architecture breakpoint glue for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `arch_kgdb_breakpoint`.
- Key types or state carriers include `regnames`.
- Important macros and constants include `_ASM_NIOS2_KGDB_H`, `CACHE_FLUSH_IS_SAFE`, `BUFMAX`, `GDB_SIZEOF_REG`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`.

## Control Flow
- The source is organized around `arch_kgdb_breakpoint`, which appear in the order callers or boot paths consume them.

## Dependencies
- This file has minimal explicit dependencies and instead relies on the generic kernel interfaces that include or invoke it.

## Integration Points
- It feeds the trap, syscall, and process-management paths in `sources/linux/arch/nios2/kernel/`, including `entry.S`, `ptrace.c`, `signal.c`, and `traps.c`.
- Its register numbering and breakpoint contract must match `sources/linux/arch/nios2/kernel/kgdb.c`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `arch_kgdb_breakpoint` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.

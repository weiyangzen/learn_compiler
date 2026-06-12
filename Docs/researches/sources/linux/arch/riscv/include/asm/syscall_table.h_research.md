# Research: sources/linux/arch/riscv/include/asm/syscall_table.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `syscall_table.h`.

## Important APIs/Data Structures
- The file is mostly declarative metadata; its main API surface is the set of constants and compile-time contracts consumed by neighboring RISC-V code.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `asm/bitsperlong.h`, `asm/syscall_table_64.h`, `asm/syscall_table_32.h`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This file is mostly compile-time validated through the RISC-V translation units that include it; runtime coverage depends on whichever subsystem consumes those definitions.

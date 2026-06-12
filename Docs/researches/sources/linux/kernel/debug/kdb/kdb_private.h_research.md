# Research: sources/linux/kernel/debug/kdb/kdb_private.h

## Purpose
`kdb_private.h` is the private interface contract shared by KDB implementation files. It defines command return codes, debugger state bits, debug flags, symbol and breakpoint structures, formatting macros, and cross-file prototypes for command parsing, memory access, symbol lookup, console I/O, task display, breakpoint management, and KGDB integration.

## Important APIs and Data Structures
- Command return codes `KDB_CMD_GO`, `KDB_CMD_CPU`, `KDB_CMD_SS`, and `KDB_CMD_KGDB` signal control-flow exits from the shell.
- `kdb_symtab_t` describes kallsyms lookup results.
- `kdb_bp_t` stores KDB breakpoint state, address, type, enable/install status, and delayed breakpoint flags.
- `KDB_STATE_*` bits and `KDB_STATE()`, `KDB_STATE_SET()`, `KDB_STATE_CLEAR()` manipulate the global `kdb_state`.
- Formatting macros adapt addresses and word sizes to 32-bit or 64-bit kernels.
- Function prototypes expose helpers implemented in `kdb_main.c`, `kdb_io.c`, `kdb_support.c`, keyboard code, breakpoint code, and backtrace code.

## Control Flow
The header does not execute logic, but it shapes KDB control flow by defining the state and return-code vocabulary used between `kdb_debugger.c`, `kdb_main.c`, and support modules. Conditional sections under `CONFIG_KGDB_KDB` and `CONFIG_KDB_KEYBOARD` select real declarations or no-op keyboard cleanup.

## Dependencies
It includes `linux/kgdb.h` and `../debug_core.h` so KDB internals can refer to KGDB state, register snapshots, and debug core helpers. It relies on KDB public definitions for command table and reason types, plus kernel task and register structures through included headers.

## Integration Points
Every researched KDB C file includes this header. It is the local ABI for exported KDB symbols, breakpoint arrays, command registration, memory read/write helpers, console input/output functions, task filtering, and debugger state flags. External KDB modules use selected exported functions declared here through their corresponding public headers or exported symbols.

## Risks
State bits are global and manipulated without conventional locking because KDB runs in a debugger-stop context; misuse outside that context would race. Return codes must not overlap with diagnostic errors, as noted by the header. The breakpoint table size is fixed at `KDB_MAXBPT`, and architecture-specific state bits occupy the high byte of `kdb_state`.

## Test/Build Signals
Build signals are compile-time: all KDB implementation files must agree on prototypes and macros under `CONFIG_KGDB_KDB` and optional keyboard support. Runtime validation comes indirectly through command dispatch, breakpoint handling, state transitions, and architecture word-size formatting.

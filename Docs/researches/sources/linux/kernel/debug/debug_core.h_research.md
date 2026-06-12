# Research: sources/linux/kernel/debug/debug_core.h

## Purpose
This private header defines the shared contract between the KGDB debug core and debugger frontends such as the GDB stub and KDB. It centralizes debugger state structures, CPU exception flags, breakpoint helper prototypes, and frontend switching return codes.

## Important APIs and Data Structures
- `struct kgdb_state` carries exception vector, signal, error code, CPU, selected thread IDs, register pointer, pass-exception flag, and optional NMI synchronization pointer.
- `DCPU_WANT_MASTER`, `DCPU_NEXT_MASTER`, `DCPU_IS_SLAVE`, and `DCPU_WANT_BT` encode per-CPU debugger state transitions.
- `struct debuggerinfo_struct` records saved register info, task pointer, return state, IRQ depth, entry count, and roundup status for each CPU.
- Prototypes expose breakpoint operations, `dbg_io_get_char()`, `gdb_serial_stub()`, `gdbstub_msg_write()`, `gdbstub_state()`, and KDB hooks.
- `DBG_PASS_EVENT` and `DBG_SWITCH_CPU_EVENT` are sentinel return values used to switch frontend mode or master CPU.

## Control Flow
The header does not execute logic, but it defines the data path used during debugger entry: `debug_core.c` fills `kgdb_state` and `kgdb_info`, then passes state to `gdbstub.c` or KDB. Frontends return sentinel values to direct the core to switch mode or hand mastership to another CPU.

## Dependencies
It depends on kernel debugger configuration, `struct pt_regs`, atomics, task structures, and KDB/KGDB declarations included by source files that include this header.

## Integration Points
`debug_core.c`, `gdbstub.c`, and KDB source files include this header for shared state. When `CONFIG_KGDB_KDB` is disabled, inline `kdb_stub()` returns `DBG_PASS_EVENT`, preserving the core/frontend interface without compiling KDB.

## Risks
Because this is a private ABI between debugger components, changing fields or sentinel values can break frontend coordination. CPU state flags are bitmasks manipulated from stopped CPU contexts; inconsistent meanings would create hangs or incorrect master CPU switching.

## Test and Build Signals
Build signals come from compiling both KGDB-only and KGDB+KDB configurations. Runtime validation is indirect through successful debugger entry, GDB packet handling, KDB commands, CPU switching, and breakpoint operations.

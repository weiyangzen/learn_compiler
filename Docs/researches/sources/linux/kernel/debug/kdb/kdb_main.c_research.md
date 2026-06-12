# Research: sources/linux/kernel/debug/kdb/kdb_main.c

## Purpose
`kdb_main.c` is the architecture-independent KDB command shell. It owns debugger environment variables, command parsing and registration, command history, permission/lockdown checks, the interactive per-CPU KDB loop, and built-in commands for memory/register inspection, task inspection, CPU switching, sysrq, dmesg, reboot, macros, and summary reporting.

## Important APIs and Data Structures
- Global state includes `kdb_flags`, `kdb_state`, `kdb_initial_cpu`, `kdb_current_task`, `kdb_current_regs`, grep state, and `kdb_cmd_enabled`.
- `kdbtab_t` command entries are held on `kdb_cmds_head`; `maintab[]` defines built-ins.
- `kdb_parse()` tokenizes a command line, handles `| grep`, dispatches registered commands, and falls back to symbol/address lookup.
- `kdb_main_loop()` coordinates master versus held CPUs and invokes `kdb_local()`.
- Environment helpers include `kdbgetenv()`, `kdbgetintenv()`, `kdbgetularg()`, `kdbgetaddrarg()`, and `kdb_set()`.
- Registration APIs `kdb_register()`, `kdb_register_table()`, and `kdb_unregister()` are exported for other KDB modules.

## Control Flow
Initialization through `kdb_init()` registers built-in commands, initializes breakpoints, and executes boot-time `kdb_cmds`. KGDB calls `kdb_main_loop()`, which releases only the controlling CPU into `kdb_local()` while other CPUs spin in hold state. `kdb_local()` prints the entry reason, prepares prompt/history state, reads commands through `kdb_getstr()`, calls `kdb_parse()`, reports diagnostics, and exits only for control results such as `go`, `cpu`, `ss`, or `kgdb`.

`kdb_parse()` performs bounded in-place tokenization with quote and escape handling, applies command permissions through `kdb_check_flags()`, runs command callbacks with `KDB_STATE_CMD` set, and sets repeat behavior. Lockdown state is checked on each local entry and strips read/write/flow-control permissions according to kernel lockdown results.

## Dependencies
This file depends on KDB console I/O and support helpers, KGDB state and register access from debug core, scheduler and task iteration APIs, kallsyms, printk/kmsg dump, sysrq, security lockdown, proc/sysctl support, SMP CPU state, and architecture-specific register definitions. It also calls breakpoint and backtrace helpers declared in `kdb_private.h`.

## Integration Points
The file is the central integration point for KDB. Other KDB modules register commands through the exported command APIs. The debugger entry/exit layer in `kdb_debugger.c` calls `kdb_main_loop()`. Console I/O uses this file's environment and grep state. Built-in commands reach kernel subsystems such as taskstats/scheduler state, sysrq, reboot, printk ring buffer, and kallsyms.

## Risks
The parser has fixed argument and buffer limits, so long commands are rejected or truncated. Memory/register write commands are powerful and depend on correct permission and lockdown enforcement. Many commands run while CPUs are stopped and cannot rely on normal locking; task and scheduler state reads are best-effort snapshots. Continuing after catastrophic errors is guarded but still risky. Command macros recursively call `kdb_parse()`, so callers must not retain static parser buffers across recursion.

## Test/Build Signals
Build coverage requires `CONFIG_KGDB_KDB`, with additional paths under `CONFIG_PRINTK`, `CONFIG_MAGIC_SYSRQ`, `CONFIG_MODULES`, `CONFIG_PROC_SYSCTL`, and architecture register definitions. Runtime signals include command parsing, history, macro definition/execution, permission masking through `kdb.cmd_enable`, lockdown behavior, built-in commands (`md`, `mm`, `rd`, `go`, `cpu`, `ps`, `dmesg`, `summary`, `per_cpu`), and CPU switching on SMP systems.

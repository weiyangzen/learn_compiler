# Research: sources/linux/kernel/debug/kdb/kdb_bt.c

## Purpose
This file implements KDB backtrace commands for the current task, a specific PID, a task-struct address, all useful tasks, or tasks running on one/all CPUs.

## Important APIs and Data Structures
- `kdb_show_stack()` wraps `show_stack()` and special-cases tasks currently running on a CPU by asking the KGDB core to dump that CPU's stack.
- `kdb_bt1()` validates a task address, applies a task-state mask, prints task metadata, and emits a stack trace.
- `kdb_bt_cpu()` maps a CPU to its current KDB task and prints a trace if the CPU is online and known.
- `kdb_bt()` dispatches user commands: `bt`, `btp`, `btt`, `bta`, and `btc`.

## Control Flow
For `bt`, the command either prints the current task or treats an address expression as an alternate stack address. `btp` resolves a PID in `init_pid_ns`; `btt` treats an address as `struct task_struct *`; `bta` walks active online CPUs first, then inactive process threads, optionally prompting between tasks; `btc` prints one CPU or all online CPUs after showing CPU status through a recursive `kdb_parse("cpu\n")`.

The stack display path increments `kdb_trap_printk` to route printk output correctly in KDB. For remote running CPUs stopped in KGDB, it temporarily raises console loglevel and uses `kdb_dump_stack_on_cpu()`.

## Dependencies
The file depends on KDB parsing/printing helpers, scheduler task iteration, PID namespace lookup, CPU/task mapping macros, NMI watchdog touching, stack dumping, console loglevel constants, and the KGDB/KDB bridge function `kdb_dump_stack_on_cpu()`.

## Integration Points
KDB command registration elsewhere routes backtrace commands to `kdb_bt()`. `debug_core.c` provides cross-CPU stack dumping for CPUs stopped in the debugger. Scheduler and process-list state provide the task traversal surfaces.

## Risks
Backtracing arbitrary task-struct addresses can fault; `kdb_bt1()` probes the first and last byte of the task struct to reduce that risk. Running-task stacks on other CPUs require those CPUs to have stopped in the debugger; otherwise KDB reports an error or missing task. `bta` can produce large output and relies on prompt and interrupt handling to stay usable.

## Test and Build Signals
Build requires `CONFIG_KGDB_KDB`. Runtime validation includes `bt`, `bt <stackaddr>`, `btp <pid>`, `btt <taskaddr>`, `bta`, and `btc` in KDB, including SMP cases where slave CPUs are stopped and can dump their own stacks.

# Research: sources/linux/arch/sh/kernel/kgdb.c

## Purpose
Architecture-specific KGDB backend for SH. It translates trap state into GDB register formats, implements single-step support, and forwards debug exceptions into KGDB core logic.

## Important APIs/Data Structures
- Key functions: `if()`, `do_single_step()`, `undo_single_step()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, `kgdb_arch_pc()`, `kgdb_arch_set_pc()`

## Control Flow
The file can plant and remove single-step traps, copy sleeping-thread registers into GDB packets, parse remote protocol commands in kgdb_arch_handle_exception(), and expose PC helpers. A die notifier funnels breakpoint/debug traps into kgdb_handle_exception() while preserving IRQ state. Init/exit register and unregister the notifier.

## Dependencies
- Included headers indicate dependencies on `linux/kgdb.h`, `linux/kdebug.h`, `linux/irq.h`, `linux/io.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `asm/cacheflush.h`, `asm/traps.h`.

## Integration Points
Hooks into the generic KGDB core via arch_kgdb_ops, into SH trap handling via the die notifier and trap handlers, and into cacheflush/debug exception machinery for safe software breakpoint patching.

## Risks
Debuggers run in exceptional contexts where reentrancy and IRQ state are dangerous. Single-step emulation depends on exact instruction semantics, so bugs can strand the debugger, corrupt breakpoints, or recurse on traps.

## Test/Build Signals
- Build signals are successful linkage against KGDB core and registration of arch_kgdb_ops. Runtime signals are functioning remote breakpoints, register reads/writes, and single-step operation during KGDB sessions.

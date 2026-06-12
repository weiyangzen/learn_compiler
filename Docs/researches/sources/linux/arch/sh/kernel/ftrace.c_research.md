# Research: sources/linux/arch/sh/kernel/ftrace.c

## Purpose
Implements SH dynamic ftrace patching and function-graph return rewriting. It replaces call sites with NOPs or tracing calls and manages code modification around NMI-sensitive contexts.

## Important APIs/Data Structures
- Key functions: `clear_mod_flag()`, `ftrace_mod_code()`, `arch_ftrace_nmi_enter()`, `arch_ftrace_nmi_exit()`, `wait_for_nmi_and_set_mod_flag()`, `wait_for_nmi()`, `do_ftrace_mod_code()`, `ftrace_modify_code()`

## Control Flow
Helper routines synthesize replacement instruction sequences, ftrace_modify_code() validates old instructions then patches text, and higher-level entry points such as ftrace_make_nop(), ftrace_make_call(), and ftrace_update_ftrace_func() drive specific transitions. Function-graph support toggles the graph caller and prepare_ftrace_return() rewrites return addresses to the graph handler when needed.

## Dependencies
- Included headers indicate dependencies on `linux/uaccess.h`, `linux/ftrace.h`, `linux/string.h`, `linux/init.h`, `linux/io.h`, `linux/kernel.h`, `asm/ftrace.h`, `asm/cacheflush.h`, `asm/unistd.h`, `trace/syscall.h`.

## Integration Points
Bridges the generic ftrace core to SH instruction encoding, cache flushing, NMI entry/exit hooks, and module text. It also interacts with unwinding and dumpstack through function-graph return stacks.

## Risks
Live text patching is inherently risky. Incorrect instruction encoding, missing cache synchronization, or racing NMI handling can leave partially modified code in execution. Function-graph return mangling also creates subtle unwind and recursion failure modes.

## Test/Build Signals
- Build signals include successful compilation without -pg self-instrumentation assumptions and linkage against trace/syscall helpers. Runtime signals are stable enable/disable of ftrace and function-graph tracing, with accurate call sites and no patching-time crashes.

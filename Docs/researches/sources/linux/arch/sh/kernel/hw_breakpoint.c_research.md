# Research: sources/linux/arch/sh/kernel/hw_breakpoint.c

## Purpose
Architecture frontend for SH hardware breakpoints built on the on-chip UBC. It translates perf breakpoint requests into SH-specific encodings, manages per-CPU slot ownership, and handles breakpoint exceptions.

## Important APIs/Data Structures
- Key functions: `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`, `get_hbp_len()`, `arch_check_bp_in_kernelspace()`, `arch_bp_generic_fields()`, `arch_build_bp_info()`, `hw_breakpoint_arch_parse()`, `flush_ptrace_hw_breakpoint()`

## Control Flow
arch_install_hw_breakpoint() and arch_uninstall_hw_breakpoint() allocate or free UBC channels. Parsing helpers validate length/type/address constraints and populate arch_hw_breakpoint state. The exception notifier path disables active breakpoints, attributes hits to kernel or user consumers, emits perf events or SIGTRAP, and then restores channels as appropriate.

## Dependencies
- Included headers indicate dependencies on `linux/init.h`, `linux/perf_event.h`, `linux/sched/signal.h`, `linux/hw_breakpoint.h`, `linux/percpu.h`, `linux/kallsyms.h`, `linux/notifier.h`, `linux/kprobes.h`, `linux/kdebug.h`, `linux/io.h`.

## Integration Points
Connects perf_event, ptrace, and the low-level UBC backend through asm/hw_breakpoint.h. It also registers trap handlers and notifier callbacks so breakpoint traps are delivered into the perf and ptrace ecosystems cleanly.

## Risks
Kernel and user breakpoints share a tiny hardware resource pool and run inside exception context. Errors can misattribute hits, miss restoring channels, or recursively trap while already handling a breakpoint. The kprobe-aware logic further raises the risk of instrumentation conflicts.

## Test/Build Signals
- Build signals are successful linkage with perf, ptrace, and UBC helpers. Runtime signals are correct install/remove behavior, delivery of SIGTRAP or perf callbacks on hit, and coexistence with ptrace single-step and kprobes.

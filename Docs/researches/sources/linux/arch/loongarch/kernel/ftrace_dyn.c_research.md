# Research: sources/linux/arch/loongarch/kernel/ftrace_dyn.c

## Purpose
Implements dynamic ftrace code patching, graph-tracing callsite updates, and ftrace regs plumbing for LoongArch.

## Important APIs/Data Structures
Key types: `plt_entry`, `module`, `dyn_ftrace`, `ftrace_ops`, `ftrace_regs`, `pt_regs`, `kprobe`, `kprobe_ctlblk`. Key entry points: `ftrace_modify_code`, `ftrace_modify_all_code`, `ftrace_graph_call`, `ftrace_modify_graph_caller`, `kprobes_inc_nmissed_count`, `instruction_pointer_set`, `__this_cpu_write`, `ftrace_test_recursion_unlock`.

## Control Flow
Main functions in this unit include `ftrace_modify_code`, `ftrace_modify_all_code`, `ftrace_graph_call`, `ftrace_modify_graph_caller`, `kprobes_inc_nmissed_count`, `instruction_pointer_set`, `__this_cpu_write`, `ftrace_test_recursion_unlock`. The dynamic tracing path validates patch locations, rewrites callsites or NOPs in-place, flushes I-cache, and supplies trampoline/register plumbing so the generic ftrace core can hand execution through LoongArch-specific stubs. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_HAVE_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_KPROBES_ON_FTRACE`.

## Dependencies
Direct dependencies visible in this file include `linux/ftrace.h`, `linux/kprobes.h`, `linux/uaccess.h`, `asm/inst.h`, `asm/module.h`. Important configuration gates are `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_HAVE_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_KPROBES_ON_FTRACE`.

## Integration Points
It integrates with runtime text patching/tracing infrastructure, so instruction encoding rules, cache flushes, and probe safety all matter.

## Risks
Runtime text patching is fragile: wrong instruction sizing, wrong branch reach calculations, or missing I-cache maintenance can crash the kernel immediately. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_HAVE_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_KPROBES_ON_FTRACE`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.

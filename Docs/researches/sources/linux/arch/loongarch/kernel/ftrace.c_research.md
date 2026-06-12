# Research: sources/linux/arch/loongarch/kernel/ftrace.c

## Purpose
Supplies LoongArch ftrace support routines for function graph tracing and syscall argument extraction that cannot be shared with the generic layer.

## Important APIs/Data Structures
Key types: `loongarch_instruction`. Key entry points: `ftrace_graph_stop`.

## Control Flow
Main functions in this unit include `ftrace_graph_stop`. Control flow is sparse because this file mainly provides small architecture helpers used by the generic tracing core at probe time and during graph-trace transitions. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_FUNCTION_GRAPH_TRACER`.

## Dependencies
Direct dependencies visible in this file include `linux/init.h`, `linux/ftrace.h`, `linux/syscalls.h`, `linux/uaccess.h`, `asm/asm.h`, `asm/asm-offsets.h`, `asm/cacheflush.h`, `asm/inst.h`, `asm/loongarch.h`, `asm/syscall.h`. Important configuration gates are `CONFIG_FUNCTION_GRAPH_TRACER`.

## Integration Points
It integrates with runtime text patching/tracing infrastructure, so instruction encoding rules, cache flushes, and probe safety all matter.

## Risks
Runtime text patching is fragile: wrong instruction sizing, wrong branch reach calculations, or missing I-cache maintenance can crash the kernel immediately. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_FUNCTION_GRAPH_TRACER`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.

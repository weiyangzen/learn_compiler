# Research: sources/linux/arch/loongarch/kernel/hw_breakpoint.c

## Purpose
Implements LoongArch perf hardware breakpoint/watchpoint management, register programming, exception decoding, and task-switch integration.

## Important APIs/Data Structures
Key types: `perf_event`, `hw_breakpoint_ops`, `task_struct`, `thread_struct`, `pt_regs`, `arch_hw_breakpoint`, `arch_hw_breakpoint_ctrl`, `perf_event_attr`. Key entry points: `DEFINE_PER_CPU`, `get_num_brps`, `get_num_wrps`, `READ_WB_REG_CASE`, `WRITE_WB_REG_CASE`, `GEN_READ_WB_REG_CASES`, `GEN_WRITE_WB_REG_CASES`, `pr_warn_once`, `unregister_hw_breakpoint`, `write_wb_reg`.

## Control Flow
Main functions in this unit include `DEFINE_PER_CPU`, `get_num_brps`, `get_num_wrps`, `READ_WB_REG_CASE`, `WRITE_WB_REG_CASE`, `GEN_READ_WB_REG_CASES`, `GEN_WRITE_WB_REG_CASES`, `pr_warn_once`, `unregister_hw_breakpoint`, `write_wb_reg`. Initialization hooks visible in-file are `arch_initcall(arch_hw_breakpoint_init);`. The implementation counts available breakpoint/watchpoint resources, allocates perf-backed slots, programs hardware registers, decodes trigger causes on exceptions, and re-applies or tears down state during task and CPU lifecycle events.

## Dependencies
Direct dependencies visible in this file include `linux/hw_breakpoint.h`, `linux/kprobes.h`, `linux/perf_event.h`, `asm/hw_breakpoint.h`.

## Integration Points
The file also hooks into boot through `arch_initcall(arch_hw_breakpoint_init);`. It integrates with perf, scheduler context-switching, and exception handling, where architectural state has to be preserved and attributed to the right task/CPU.

## Risks
Debug-state ownership is subtle across CPUs and tasks; slot leaks or wrong register programming can destabilize exception handling or misattribute events.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks. Because the file registers init hooks, boot logs and init sequencing are direct validation points. Debugger/perf smoke tests are important because register marshalling and exception ownership bugs rarely show up in compile-only coverage.

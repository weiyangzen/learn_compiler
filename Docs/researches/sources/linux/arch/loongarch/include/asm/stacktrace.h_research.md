# Research: sources/linux/arch/loongarch/include/asm/stacktrace.h

## Purpose
Declares LoongArch stack-walking interfaces and task/regs helpers used by stack dumping, sched diagnostics, and unwinder backends.

## Important APIs/Data Structures
Key types: `stack_type`, `stack_info`, `stack_frame`, `task_struct`, `pt_regs`. Notable macros/constants: `STR_LONG_L`, `STR_LONG_S`, `STR_LONGSIZE`, `STORE_ONE_REG`, `CSRRD_ONE_REG`. Key entry points: `in_irq_stack`, `in_task_stack`, `get_stack_info`, `__volatile__`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `in_irq_stack`, `in_task_stack`, `get_stack_info`, `__volatile__`.

## Dependencies
Direct dependencies visible in this file include `asm/asm.h`, `asm/ptrace.h`, `asm/loongarch.h`, `asm/unwind_hints.h`, `linux/stringify.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.

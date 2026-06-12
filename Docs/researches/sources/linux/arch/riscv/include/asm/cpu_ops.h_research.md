# Research: sources/linux/arch/riscv/include/asm/cpu_ops.h

## Purpose
This header provides CPU control and execution context for the RISC-V Linux port, with its visible interface centered on `__ASM_CPU_OPS_H`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Important data shapes include structs `struct cpu_operations`, `struct task_struct`.
- Notable macros/constants: `__ASM_CPU_OPS_H`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __ASM_CPU_OPS_H, ifdef  CONFIG_HOTPLUG_CPU.

## Dependencies
- Direct includes: `linux/init.h`, `linux/sched.h`, `linux/threads.h`.
- Important build-time gates: `CONFIG_HOTPLUG_CPU`.

## Integration Points
Integration happens through neighbor headers such as `linux/init.h`, `linux/sched.h`, `linux/threads.h`; type contracts like `struct cpu_operations`, `struct task_struct`; macro-based inclusion sites using `__ASM_CPU_OPS_H`. In practice this places the file inside the RISC-V CPU control and execution context layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_HOTPLUG_CPU`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.

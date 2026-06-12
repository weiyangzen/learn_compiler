# Research: sources/linux/arch/sh/include/asm/smp.h

## Purpose
Defines SH SMP state, CPU maps, and helper entry points that coordinate secondary CPU startup and IPIs.

## Important APIs/Data Structures
- Primary callable routines include `smp_message_recv`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `native_play_dead`, `native_cpu_die`, `native_cpu_disable`, `play_dead_common`, `__cpu_disable`, ....
- Key data structures or typed layouts include `struct of_cpu_method`, `enum (anonymous)`.
- Important macros and constants include `__ASM_SH_SMP_H`, `raw_smp_processor_id()`, `cpu_number_map(cpu)`, `cpu_logical_map(cpu)`, `CPU_METHOD_OF_DECLARE(name, _method, _ops)`, `hard_smp_processor_id()`.
- Direct include dependencies visible in the file are `<linux/bitops.h>`, `<linux/cpumask.h>`, `<asm/smp-ops.h>`, `<linux/atomic.h>`, `<asm/current.h>`, `<asm/percpu.h>`.

## Control Flow
- The file's executable flow is concentrated in `smp_message_recv`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `native_play_dead`, `native_cpu_die`, `native_cpu_disable`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/bitops.h>`, `<linux/cpumask.h>`, `<asm/smp-ops.h>`, `<linux/atomic.h>`, `<asm/current.h>`, `<asm/percpu.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_HOTPLUG_CPU`, `CONFIG_SMP`.
- Cross-file linkage is visible through extern declarations like `__cpu_disable`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- SMP state and bring-up bugs often only appear on multi-core hardware and can hang CPUs before useful logging exists.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `smp_message_recv`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `native_play_dead`, `native_cpu_die`, `native_cpu_disable`, ....
- File shape signal: this header is 83 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.

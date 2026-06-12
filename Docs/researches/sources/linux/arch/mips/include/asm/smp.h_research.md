# Research: sources/linux/arch/mips/include/asm/smp.h

## Purpose
This header is the main MIPS architecture SMP interface exposed to the rest of the kernel. It declares CPU-topology maps, SMP IPI action codes, and the inline helpers that generic code uses to send cross-CPU work.

## Important APIs/Data Structures
Important globals include `smp_num_siblings`, `cpu_sibling_map[]`, `cpu_core_map[]`, `cpu_foreign_map[]`, `cpu_coherent_mask`, `smp_max_threads`, `__cpu_number_map`, and `__cpu_logical_map`. Important entry points are `raw_smp_processor_id()`, `smp_bootstrap`, `start_secondary`, `calculate_cpu_foreign_map`, `mips_smp_ipi_allocate`, and `mips_smp_ipi_free`. The header also defines the IPI action constants `SMP_RESCHEDULE_YOURSELF`, `SMP_CALL_FUNCTION`, and `SMP_ICACHE_FLUSH`.

## Control Flow
Runtime control flow is mostly thin wrappers over the platform ops table from `asm/smp-ops.h`. `arch_smp_send_reschedule`, `arch_send_call_function_single_ipi`, and `arch_send_call_function_ipi_mask` forward actions into `mp_ops`. Hotplug and kexec helpers similarly delegate into the registered implementation when enabled. `raw_smp_processor_id()` is split between a VDSO-specific compile-time error path and the usual `current_thread_info()->cpu` fast path.

## Dependencies
The file depends on compiler, linkage, threads, and cpumask headers plus `asm/smp-ops.h`. It assumes the existence of `current_thread_info()`, `struct cpumask`, and the registered `mp_ops` implementation, and it is shaped by `CONFIG_HOTPLUG_CPU` and `CONFIG_KEXEC_CORE`.

## Integration Points
Generic scheduler/IPI infrastructure, CPU hotplug, call-function helpers, kexec shutdown, and topology-aware scheduling all integrate through this header. It is effectively the architecture-facing front door for MIPS SMP behavior.

## Risks
The header centralizes dispatch into `mp_ops`, so incorrect registration or incomplete ops can break core kernel behavior broadly. The CPU-number and logical-map arrays are global contracts that other code will trust. The VDSO guard around `raw_smp_processor_id()` shows that misuse in the wrong context is considered serious enough to fail compilation.

## Test/Build Signals
Build signal: successful compilation of MIPS SMP and UP builds with the expected optional hotplug/kexec sections. Runtime signals are correct CPU numbering, successful secondary startup, functional reschedule/call-function IPIs, and accurate sibling/core/foreign topology maps.

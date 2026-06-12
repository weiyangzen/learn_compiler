# Research: sources/linux/arch/loongarch/include/asm/smp.h

## Purpose
Declares LoongArch SMP bootstrap state, IPI entry points, per-CPU boot handoff data, and topology helpers used by secondary CPU startup and cross-CPU coordination.

## Important APIs/Data Structures
Key types: `smp_ops`, `cpumask`, `task_struct`, `seq_file`, `secondary_data`. Notable macros/constants: `__ASM_SMP_H`, `raw_smp_processor_id`, `cpu_number_map`, `cpu_logical_map`, `cpu_physical_id`, `ACTION_BOOT_CPU`, `ACTION_RESCHEDULE`, `ACTION_CALL_FUNCTION`, `ACTION_IRQ_WORK`, `ACTION_CLEAR_VECTOR`. Key entry points: `void`, `loongson_smp_setup`, `loongson_prepare_cpus`, `loongson_boot_secondary`, `loongson_init_secondary`, `loongson_smp_finish`, `loongson_cpu_disable`, `loongson_cpu_die`, `__compiletime_error`, `vdso_smp_processor_id`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `void`, `loongson_smp_setup`, `loongson_prepare_cpus`, `loongson_boot_secondary`, `loongson_init_secondary`, `loongson_smp_finish`, `loongson_cpu_disable`, `loongson_cpu_die`, `__compiletime_error`, `vdso_smp_processor_id`. Behavior changes materially under configuration guards such as `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`.

## Dependencies
Direct dependencies visible in this file include `linux/atomic.h`, `linux/bitops.h`, `linux/linkage.h`, `linux/threads.h`, `linux/cpumask.h`. Important configuration gates are `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.

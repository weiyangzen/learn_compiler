# Research: sources/linux/arch/xtensa/include/asm/smp.h

## Purpose
- Defines the Xtensa SMP hook surface and lightweight per-CPU metadata shared by generic SMP code and Xtensa startup/IPI logic.

## Important APIs/Data Structures
- `raw_smp_processor_id()`, `cpu_logical_map()`, and `struct start_info` used to seed a secondary CPU's stack.
- SMP hooks such as `secondary_start_kernel()`, `secondary_init_irq()`, `ipi_init()`, `arch_send_call_function_*()`, and optional hotplug helpers.

## Control Flow
- Only active under `CONFIG_SMP`; hotplug-specific declarations appear under `CONFIG_HOTPLUG_CPU`.

## Dependencies
- Depends on thread-info accessors for CPU IDs and on generic `cpumask` / `seq_file` types.

## Integration Points
- Implemented by Xtensa SMP code and referenced by `irq.c`, boot assembly, and generic scheduler or call-function infrastructure.

## Risks
- The declarations define the C/assembly boundary for secondary bring-up and CPU teardown, so missing or mismatched hooks break SMP boot quickly.

## Test/Build Signals
- Build signal is successful SMP-only compilation.
- Runtime signals are correct secondary startup, IPI delivery, and CPU hotplug transitions.

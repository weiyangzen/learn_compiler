# Research: sources/linux/arch/arm64/kernel/smp.c

## Purpose
- Owns arm64 SMP bring-up, CPU hotplug shutdown hooks, CPU enumeration, and inter-processor interrupt handling.
- Bridges firmware-specific CPU operations with generic Linux CPU lifecycle management.

## Important APIs/Data Structures
- `secondary_data` communicates boot parameters to a new secondary CPU.
- `__cpu_up`, `secondary_start_kernel`, `__cpu_disable`, and `cpu_die` cover boot and hot-unplug transitions.
- `set_smp_ipi_range_percpu`, `ipi_setup`, `ipi_handler`, and `do_handle_IPI` manage SGI/LPI-backed IPIs.
- `cpu_logical_map`, MPIDR parsing, ACPI MADT state, and DT enumeration form the CPU discovery model.
- `pcpu_ipi_desc` tracks per-CPU IRQ descriptors when IPIs are per-CPU LPIs instead of shared SGIs.

## Control Flow
- Boot CPU discovers CPUs from DT or ACPI in `smp_init_cpus`, initializes per-CPU operations, then prepares them in `smp_prepare_cpus`.
- `__cpu_up` publishes `secondary_data`, triggers the firmware boot method, and waits for `secondary_start_kernel` to mark the CPU online.
- `secondary_start_kernel` installs the runtime MM context, validates CPU capabilities, initializes topology/NUMA/IPIs, then enters the generic idle startup path.
- Runtime cross-CPU work uses `smp_cross_call` plus `do_handle_IPI` to dispatch reschedule, function-call, stop, timer, irq-work, backtrace, and KGDB IPIs.
- Hotplug shutdown calls `__cpu_disable`, tears down IPIs and topology/NUMA state, then `cpu_die` hands final shutdown to platform `cpu_ops`.

## Dependencies
- Depends heavily on `asm/cpu_ops.h`, GICv3 IRQ support, NUMA, topology, KVM hyp relocation helpers, and generic CPU hotplug infrastructure.
- Uses ACPI MADT parsing and OF CPU-node enumeration without embedding platform-specific boot mechanisms directly.

## Integration Points
- Central integration point between firmware CPU enable methods, scheduler/RCU startup, NUMA/topology registration, and GIC interrupt routing.
- Exposes architecture callbacks such as `arch_send_call_function_ipi_mask`, `arch_smp_send_reschedule`, `smp_send_stop`, and CPU registration helpers.
- KVM integration appears in `hyp_mode_check` and `cpus_are_stuck_in_kernel`, tying SMP state to hyp relocation and protected KVM constraints.

## Risks
- Secondary boot failure handling is subtle; mismatched boot status or firmware behavior can leave CPUs stuck in kernel text.
- IPI setup must match the interrupt-controller mode exactly; SGI vs LPI misconfiguration breaks scheduler and stop IPIs system-wide.
- Stop/crash-stop logic intentionally operates without full hotplug serialization, so races with late onlining remain a known edge.
- CPU enumeration rejects duplicate MPIDRs; firmware table mistakes directly reduce usable CPUs.

## Test/Build Signals
- Rich init sequencing through `smp_init_cpus`, `smp_prepare_cpus`, and `smp_cpus_done` gives good boot-log checkpoints.
- Trace hooks `trace_ipi_entry`, `trace_ipi_exit`, and `trace_ipi_raise` provide runtime observability for IPI behavior.
- Multiple `CONFIG_*` branches for hotplug, ACPI, KEXEC, KGDB, and IRQ-work indicate broad build-matrix sensitivity.

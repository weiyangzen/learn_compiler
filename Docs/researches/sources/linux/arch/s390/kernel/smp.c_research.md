# Research: sources/linux/arch/s390/kernel/smp.c

## Purpose
- Provides s390 CPU discovery, SIGP-based bring-up/teardown, inter-CPU signaling, topology-facing CPU state, crash-dump CPU capture, and CPU sysfs control for SMP and hotplug.

## Important APIs and Data Structures
- `DEFINE_PER_CPU(struct pcpu, pcpu_devices)`: per-logical-CPU state including SIGP address, external-call bitmask, polarization, and capacity.
- `pcpu_alloc_lowcore()/pcpu_prepare_secondary()/pcpu_start_fn()`: allocate and arm lowcore plus restart state for secondary CPUs.
- `smp_detect_cpus()`, `smp_prepare_cpus()`, `__cpu_up()`, `__cpu_disable()`, `__cpu_die()`: primary lifecycle entry points.
- `pcpu_ec_call()` and `smp_handle_ext_call()`: the external-call IPI path used for reschedule, call-function, machine-check, and irq-work events.
- Sysfs helpers `configure`, `address`, and root-level `rescan` expose CPU configuration and hotplug behavior to userspace.

## Control Flow
- Early boot parses `smt=` and `possible_cpus=`, discovers configured/standby cores via SCLP or SIGP fallback, selects the boot-core type, and programs SMT mode with `SIGP_SET_MULTI_THREADING`.
- `smp_prepare_boot_cpu()` and `smp_prepare_cpus()` establish the boot CPU’s `pcpu`, register external interrupts for emergency/external-call processing, and rescan the machine’s CPU inventory.
- `__cpu_up()` resets a target CPU, allocates lowcore/stacks, copies control-register state, attaches the idle task, triggers restart, and waits for `smp_start_secondary()` to mark the CPU online.
- Runtime IPIs set bits in `pcpu->ec_mask`, send `SIGP_EXTERNAL_CALL`, and are drained by `smp_handle_ext_call()` into scheduler, smp-call, machine-check, or irq-work handlers.
- Hot-unplug clears online state, updates masks/topology, disables pfault and interrupt sources, waits for `SIGP_STOP`, then tears down lowcore and init-mm attachment.

## Dependencies
- s390 SIGP instructions, lowcore/absolute lowcore handling, pfault, vtime, vdso getcpu setup, topology, CPU hotplug core, SCLP core configuration, and crash-dump save-area helpers.
- Generic Linux SMP layers such as cpumasks, CPUHP, irq-work, stop paths, and scheduler IPIs.

## Integration Points
- Exports `arch_vcpu_is_preempted()`, `smp_yield_cpu()`, and CPU address/polarization/capacity helpers consumed by scheduling, virtualization, and topology code.
- Coordinates with `topology.c` through `smp_cpu_state_mutex`, capacity/polarization setters, `update_cpu_masks()`, and topology change heuristics.
- Crash paths integrate with kdump/zfcpdump logic via `smp_save_dump_ipl_cpu()` and `smp_save_dump_secondary_cpus()`.

## Risks
- SIGP sequencing is hardware-specific and failure-prone; incomplete reset/prefix programming or missed stop conditions can leave CPUs half-alive.
- Hotplug state changes must stay consistent across `cpu_present`, `cpu_online`, topology masks, lowcore mappings, and sysfs-visible state.
- Crash-dump collection temporarily alters SMT mode and depends on store-status semantics; mistakes would compromise postmortem data.

## Test/Build Signals
- Boot logs report configured and standby CPU counts; successful secondary online transitions exercise the main path.
- Functional signals include working `smp_call_function*`, CPU hotplug, `/sys/devices/system/cpu/*/{configure,address}`, and root `rescan`.
- Crash-dump validation depends on successful save-area creation for boot and secondary CPUs when dump modes are active.

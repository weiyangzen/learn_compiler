# Research: sources/linux/arch/arm64/kernel/psci.c

## Purpose
- Provides the arm64 `cpu_operations` backend that boots and hotplugs CPUs via PSCI firmware calls.
- Encapsulates PSCI-specific checks for CPU bring-up, CPU_OFF availability, and death confirmation.

## Important APIs/Data Structures
- `cpu_psci_ops`: exported `struct cpu_operations` instance bound to the `"psci"` backend.
- Boot hooks: `cpu_psci_cpu_prepare()`, `cpu_psci_cpu_boot()`.
- Hotplug hooks under `CONFIG_HOTPLUG_CPU`: `cpu_psci_cpu_can_disable()`, `cpu_psci_cpu_disable()`, `cpu_psci_cpu_die()`, `cpu_psci_cpu_kill()`.

## Control Flow
- Boot prepare verifies `psci_ops.cpu_on` exists; actual boot issues `cpu_on()` using the logical CPU’s MPIDR and `secondary_entry` physical address.
- Hotplug disable rejects CPUs that host a resident trusted OS and fails early if `cpu_off` is unsupported.
- `cpu_psci_cpu_kill()` polls `affinity_info()` for up to roughly 100 ms to confirm the target CPU reached `OFF`.

## Dependencies
- Depends on global `psci_ops`, logical-to-physical CPU mapping, secondary boot entry code, and generic CPU hotplug interfaces.
- Uses firmware-facing PSCI constants from UAPI and kernel PSCI support.

## Integration Points
- Selected through arm64 CPU operations setup during boot in `setup.c`.
- Coordinates firmware CPU management with generic SMP and hotplug control flow.

## Risks
- Firmware behavior is trusted heavily; inconsistent PSCI implementations can break boot or hotplug semantics.
- The kill path is only a polling heuristic when `affinity_info` exists, so cleanup can time out despite eventual CPU shutdown.

## Test/Build Signals
- Runtime logs report missing methods, boot failures, and slow/incomplete CPU shutdown.
- `CONFIG_HOTPLUG_CPU` changes both code generation and available validation paths.


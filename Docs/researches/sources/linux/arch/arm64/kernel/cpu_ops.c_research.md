# Research: sources/linux/arch/arm64/kernel/cpu_ops.c

## Purpose
- Selects and stores the per-CPU bring-up operations used for secondary CPU boot on ARM64.

## Important APIs/data structures
- `init_cpu_ops(int cpu)` reads the CPU's enable method and binds the matching `struct cpu_operations` implementation into `cpu_ops[cpu]`.
- `get_cpu_ops(int cpu)` returns the selected operations.
- Static helpers `cpu_get_ops()` and `cpu_read_enable_method()` abstract the DT-versus-ACPI policy.

## Control flow
- The file keeps separate supported-operation tables for device-tree systems and ACPI systems. For each CPU, it reads `enable-method` from DT or ACPI, looks up the named backend, and stores the pointer.
- Boot CPU special cases avoid spurious warnings when firmware does not require an enable method for CPU 0.

## Dependencies
- Depends on ACPI enable-method helpers, OF CPU nodes, string matching, and the backend `cpu_operations` implementations for spin-table, PSCI, and optionally ACPI parking protocol.

## Integration points
- Used by secondary CPU bring-up and hotplug preparation paths that need a uniform way to invoke architecture-specific boot methods.

## Risks
- A missing or unsupported enable method blocks CPU bring-up and is only diagnosable through early boot logs.
- DT and ACPI paths have slightly different assumptions for CPU 0, so refactors need to preserve those policy differences.

## Test/build signals
- Build behavior changes with `CONFIG_ARM64_ACPI_PARKING_PROTOCOL` and with ACPI enablement.
- Runtime signals are warnings about missing or unsupported enable methods during SMP initialization.

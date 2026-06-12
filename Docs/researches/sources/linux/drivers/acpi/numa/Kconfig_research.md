# Research: sources/linux/drivers/acpi/numa/Kconfig

## Purpose
This `Kconfig` file defines the configuration surface for ACPI NUMA support outside x86 and for optional HMAT parsing/reporting. It is build metadata rather than executable logic.

## Important APIs/Data Structures
There are no C APIs or runtime data structures here. The important configuration symbols are:
- `CONFIG_ACPI_NUMA`, default-enabled when `NUMA && !X86`
- `CONFIG_ACPI_HMAT`, a user-visible boolean that depends on `ACPI_NUMA`

`CONFIG_ACPI_HMAT` also selects `HMEM_REPORTING` and `MEMREGION`, which are required by the HMAT driver implementation.

## Control Flow
The control flow is configuration-time only. Enabling `ACPI_NUMA` controls whether `srat.c` is built from the sibling `Makefile`. Enabling `ACPI_HMAT` additionally pulls in `hmat.c` and its supporting memory-reporting infrastructure.

The help text for `ACPI_HMAT` describes the intended runtime behavior: parse HMAT, register memory initiators and targets, and export node performance data through sysfs when available.

## Dependencies
`ACPI_NUMA` depends on generic kernel NUMA support and excludes x86 here because x86 handles its ACPI NUMA configuration elsewhere.

`ACPI_HMAT` depends on `ACPI_NUMA` and indirectly on the subsystems selected via `HMEM_REPORTING` and `MEMREGION`.

## Integration Points
This file drives whether the ACPI NUMA source files in this directory participate in the kernel build at all. It is the configuration entry point for the HMAT runtime described in `hmat.c`.

## Risks
The main risk is configuration skew: disabling `ACPI_HMAT` removes heterogeneous memory attribute reporting even if firmware provides HMAT tables, and disabling `ACPI_NUMA` removes the whole SRAT/HMAT path for affected architectures.

## Test/Build Signals
The build signal is direct: the symbols defined here control object inclusion from `numa/Makefile`.

At runtime, successful HMAT/SRAT behavior is only possible when the corresponding config symbols enabled this directory’s code paths.

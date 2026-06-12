# Research: sources/linux/drivers/acpi/apei/Kconfig

## Purpose
This Kconfig file defines the configuration surface for Linux's APEI subsystem and its optional consumers such as GHES, PCIe AER integration, memory-failure recovery, EINJ, NVIDIA vendor handling, and ERST debug support. It captures both platform capability gates and the user-visible help text describing each feature's intent.

## Important APIs/Data Structures
There are no C APIs here; the important "interfaces" are the config symbols `HAVE_ACPI_APEI`, `HAVE_ACPI_APEI_NMI`, `ACPI_APEI`, `ACPI_APEI_GHES`, `ACPI_APEI_PCIEAER`, `ACPI_APEI_SEA`, `ACPI_APEI_MEMORY_FAILURE`, `ACPI_APEI_EINJ`, `ACPI_APEI_EINJ_CXL`, `ACPI_APEI_GHES_NVIDIA`, and `ACPI_APEI_ERST_DEBUG`. The file also records `depends on`, `select`, and `default` relationships that shape build-time integration.

## Control Flow
Control flow here is declarative: enabling `ACPI_APEI` exposes the base platform error interface and selects `MISC_FILESYSTEMS`, `PSTORE`, and `UEFI_CPER`, while follow-on symbols layer more specific behaviors on top of that baseline. Subfeatures either depend directly on the base APEI symbol or on specific platform/tooling prerequisites like `DEBUG_FS`, `PCIEAER`, `ARM64`, `MEMORY_FAILURE`, or `CXL_BUS`.

## Dependencies
The whole menu hangs off architecture-supplied `HAVE_ACPI_APEI`, and several entries add further dependencies for architecture, RAS, debugfs, or bus subsystems. `ACPI_APEI_GHES` also selects `ACPI_HED`, `IRQ_WORK`, `GENERIC_ALLOCATOR`, and optionally `ARM_SDE_INTERFACE`.

## Integration Points
This file is the build-time contract that determines whether `apei-base.c`, `bert.c`, `ghes.c`, `erst.c`, `einj-core.c`, and related objects are compiled and linked. It also ties APEI support into broader kernel services such as pstore, CPER decoding, memory failure handling, PCIe AER, and CXL error injection.

## Risks
Because configuration dependencies are layered, an incorrect `depends on` or `select` here could produce broken partial builds or omit critical support code for a chosen feature. The mixture of `bool`, `tristate`, and `default` semantics also matters for link behavior and module availability.

## Test/Build Signals
The primary signals are successful Kconfig resolution and expected object selection in builds with different symbol combinations. Practical validation includes checking that enabling `ACPI_APEI_EINJ` exposes debugfs-driven injection support, that `ACPI_APEI_GHES` pulls in its required helpers, and that unsupported architectures correctly hide the menu through `HAVE_ACPI_APEI`.

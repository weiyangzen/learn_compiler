# Research: sources/linux/drivers/acpi/Kconfig

## Purpose
This file is the configuration surface for the ACPI subsystem and its driver set. It defines the top-level `ACPI` menu, the dependency graph for core ACPI services, and the feature toggles that control whether the listed driver sources are built or enabled.

## Important APIs/Data Structures
There is no runtime API here; the important structures are Kconfig symbols and their dependency/select relationships. Relevant symbols for the listed sources include `ACPI`, `ACPI_DEBUGGER_USER`, `ACPI_FPDT`, `ACPI_LPIT`, `ACPI_AC`, `ACPI_TAD`, `ACPI_PROCESSOR`, `ACPI_IPMI`, `ACPI_PROCESSOR_AGGREGATOR`, `ACPI_EXTLOG`, `ACPI_ADXL`, `ACPI_CONFIGFS`, `ACPI_PCC`, `ACPI_FFH`, and `ACPI_MRRM`. Core gating symbols such as `ARCH_SUPPORTS_ACPI`, `ACPI_SLEEP`, `ACPI_HOTPLUG_MEMORY`, and `ACPI_CPPC_LIB` shape downstream compilation.

## Control Flow
The file enters an `if ACPI` block after `menuconfig ACPI`, then exposes core library toggles, debugger options, firmware-table support, and device-driver stanzas. Each entry constrains compilation through `depends on`, enables prerequisites through `select`, and in some cases assigns defaults (`default y` or computed defaults). Sub-Kconfig files for `nfit`, `numa`, `apei`, `dptf`, `pmic`, `arm64`, and `riscv` are sourced from here.

## Dependencies
Dependencies are entirely declarative but materially important: for example `ACPI_EXTLOG` requires `X86_MCE`, `X86_LOCAL_APIC`, and `EDAC`; `ACPI_IPMI` depends on `IPMI_HANDLER`; `ACPI_TAD` depends on `SYSFS && PM_SLEEP`; `ACPI_PROCESSOR_AGGREGATOR` depends on `ACPI_PROCESSOR && X86`; and `ACPI_PCC` depends on `PCC`.

## Integration Points
`Makefile` consumes these symbols through `obj-$()` and `acpi-$()` assignments. The driver sources listed in the work item are directly gated by the corresponding config options defined here.

## Risks
Mis-specified dependencies here cause silent underbuilds or invalid configurations. Because some options are `bool` and others `tristate`, module-vs-builtin behavior is controlled at this layer. Default selections such as `ACPI_PROCESSOR` and `ACPI_AC` being `y` on common architectures strongly affect test coverage expectations.

## Test/Build Signals
This file is itself a build signal. Verification consists of checking that each listed source has a matching symbol or unconditional inclusion path and that dependency chains are satisfiable on intended architectures.

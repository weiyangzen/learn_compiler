# Research: sources/linux/drivers/idle/Kconfig

## Purpose
This Kconfig file exposes the `INTEL_IDLE` cpuidle driver option. It controls whether the kernel builds support for Intel-specific hardware idle states through `intel_idle`.

## Important APIs/Data Structures
The only symbol is `config INTEL_IDLE`, a boolean option labeled "Cpuidle Driver for Intel Processors". It depends on `CPU_IDLE`, `X86`, and `CPU_SUP_INTEL`.

## Control Flow
Kconfig presents the option only when the dependency chain is satisfied. If enabled, the corresponding Makefile builds `intel_idle.o`.

## Dependencies
Dependencies are Kconfig symbols from the CPU idle framework, x86 architecture, and Intel CPU support. The help text notes that `acpi_idle` can coexist for processors unsupported by `intel_idle`.

## Integration Points
`sources/linux/drivers/idle/Makefile` consumes `CONFIG_INTEL_IDLE` to include `intel_idle.o`. The option integrates with the kernel cpuidle subsystem and x86 CPU configuration.

## Risks
The option is architecture- and vendor-specific; enabling is impossible without the dependency symbols. Behavioral coverage depends on the separate `intel_idle.c`, which is outside this work item and not researched here.

## Test/Build Signals
Build signals are Kconfig resolution of `CONFIG_INTEL_IDLE=y` or unset, followed by Makefile inclusion of `intel_idle.o` only when enabled. Runtime signals would come from cpuidle driver registration, outside this file.

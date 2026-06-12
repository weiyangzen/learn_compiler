# Research: sources/linux/drivers/powercap/Kconfig

## Purpose
This Kconfig file defines configuration switches for the generic powercap sysfs framework and client drivers in `drivers/powercap`.

## Important APIs and Data Structures
- `menuconfig POWERCAP` gates the generic power capping sysfs interface.
- `INTEL_RAPL_CORE`, `INTEL_RAPL`, and `INTEL_RAPL_TPMI` configure Intel RAPL backends.
- `IDLE_INJECT` enables the idle injection framework and depends on `CPU_IDLE`.
- `ARM_SCMI_POWERCAP` enables the SCMI powercap driver.
- `DTPM`, `DTPM_CPU`, and `DTPM_DEVFREQ` enable dynamic thermal power management powercap hierarchy and backends.

## Control Flow
The file has no runtime control flow. Build configuration starts with `POWERCAP`; when enabled, nested options become visible. Selecting RAPL frontend options selects `INTEL_RAPL_CORE`. DTPM backend options depend on the DTPM core and energy-model or SMP prerequisites.

## Dependencies
Dependencies include architecture/platform features such as `X86`, `PCI`, `INTEL_TPMI`, `CPU_IDLE`, `ARM_SCMI_PROTOCOL`, `OF`, `ENERGY_MODEL`, and `SMP`. These symbols determine whether corresponding objects can be built by the Makefile.

## Integration Points
The options feed `drivers/powercap/Makefile`, controlling which source files are compiled. The user-visible help text defines the intended role of each backend and whether modules are produced.

## Risks
`DTPM` is marked experimental but is a bool without an explicit `EXPERIMENTAL` dependency. `INTEL_RAPL_CORE` is tristate but hidden and selected by frontends. Incorrect dependency changes here can create missing-symbol builds in the Makefile-controlled objects.

## Test and Build Signals
Build validation should exercise representative configurations: `POWERCAP=n`, `POWERCAP=y` with no clients, Intel RAPL MSR/TPMI combinations, `IDLE_INJECT=y`, `ARM_SCMI_POWERCAP=m/y`, and DTPM CPU/devfreq variants with and without required dependencies.

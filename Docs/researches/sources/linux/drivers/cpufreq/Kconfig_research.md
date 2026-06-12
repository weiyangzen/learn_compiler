# Research: sources/linux/drivers/cpufreq/Kconfig

## Purpose
This Kconfig file is the top-level configuration entry point for the Linux CPU frequency scaling subsystem. It defines the core `CPU_FREQ` feature gate, default governor selection, generic cpufreq drivers, and the architecture-specific Kconfig fan-out that pulls in x86, ARM, PowerPC, MIPS, LoongArch, SPARC, SuperH, QorIQ, and ACPI CPPC support.

## Important APIs/Data Structures
- `config CPU_FREQ` is the root enable for the subsystem.
- `choice "Default CPUFreq governor"` controls which governor is selected at boot, with architecture- and driver-specific defaults.
- Core governor symbols include `CPU_FREQ_GOV_PERFORMANCE`, `CPU_FREQ_GOV_POWERSAVE`, `CPU_FREQ_GOV_USERSPACE`, `CPU_FREQ_GOV_ONDEMAND`, `CPU_FREQ_GOV_CONSERVATIVE`, and `CPU_FREQ_GOV_SCHEDUTIL`.
- Generic driver symbols include `CPUFREQ_DT`, `CPUFREQ_DT_RUST`, `CPUFREQ_VIRT`, and `CPUFREQ_DT_PLATDEV`.
- Architecture integration points are the `source` lines for `Kconfig.x86`, `Kconfig.arm`, and `Kconfig.powerpc`.

## Control Flow
- The file opens with `menu "CPU Frequency scaling"` and makes nearly everything conditional on `if CPU_FREQ`.
- Once enabled, it declares internal helper symbols (`CPU_FREQ_GOV_ATTR_SET`, `CPU_FREQ_GOV_COMMON`), optional statistics support, then a default-governor choice with conditional defaults.
- Governor configs describe module names and dependency relationships, for example `CPU_FREQ_GOV_ONDEMAND` and `CPU_FREQ_GOV_CONSERVATIVE` both select `CPU_FREQ_GOV_COMMON`.
- The generic cpufreq driver options are defined next, followed by architecture-specific inclusions and architecture-local driver symbols that live directly in this top-level file.
- The file ends by closing the `CPU_FREQ` conditional and the menu.

## Dependencies
- Depends on the broader kernel Kconfig language and symbols such as `SMP`, `X86`, `ARM`, `OF`, `HAVE_CLK`, `RUST`, `GENERIC_ARCH_TOPOLOGY`, and `ACPI_PROCESSOR`.
- Pulls in more detailed architecture driver menus from `drivers/cpufreq/Kconfig.x86`, `drivers/cpufreq/Kconfig.arm`, and `drivers/cpufreq/Kconfig.powerpc`.
- Its symbol definitions drive object selection in `drivers/cpufreq/Makefile`.

## Integration Points
- The governor symbols map directly to object files such as `cpufreq_performance.o` and `cpufreq_ondemand.o` in the Makefile.
- `CPUFREQ_DT`, `CPUFREQ_DT_RUST`, `CPUFREQ_VIRT`, and `CPUFREQ_DT_PLATDEV` are the bridge from generic cpufreq policy code to platform-specific implementations.
- The default-governor choice influences boot-time policy selection even before userspace changes governors.

## Risks
- Default-governor logic is spread across several conditional defaults; architecture or driver additions can accidentally change boot behavior if their conditions overlap unexpectedly.
- Some symbols select support code implicitly, so enabling a seemingly simple governor or driver can pull in more subsystem dependencies than users expect.
- This file mixes core framework symbols with some architecture-local drivers, which makes dependency auditing broader than the file name alone suggests.

## Test/Build Signals
- Primary build signal is successful Kconfig processing and the expected object selection in `drivers/cpufreq/Makefile`.
- Runtime signals include presence of cpufreq governors, sysfs policy interfaces, and the chosen default governor after boot.
- The help text repeatedly points to `Documentation/admin-guide/pm/cpufreq.rst`, indicating documentation-backed behavior rather than in-file tests.

# Research: sources/linux/drivers/cpufreq/Kconfig.x86

## Purpose
This Kconfig fragment defines the x86-specific cpufreq driver menu. It covers modern policy drivers like Intel and AMD pstate, legacy ACPI and PowerNow/SpeedStep drivers, and several platform- or vendor-specific frequency scaling implementations and compatibility knobs.

## Important APIs/Data Structures
- Major modern symbols are `X86_INTEL_PSTATE`, `X86_AMD_PSTATE`, and `X86_ACPI_CPUFREQ`.
- `X86_AMD_PSTATE_DEFAULT_MODE`, `X86_AMD_PSTATE_DYNAMIC_EPP`, and `X86_AMD_PSTATE_UT` extend AMD pstate policy, runtime behavior, and testing.
- Legacy and niche symbols include `X86_POWERNOW_K8`, `X86_SPEEDSTEP_CENTRINO`, `X86_P4_CLOCKMOD`, `X86_LONGRUN`, `X86_LONGHAUL`, and `X86_E_POWERSAVER`.
- Shared helper/configuration symbols include `X86_SPEEDSTEP_LIB`, `X86_SPEEDSTEP_RELAXED_CAP_CHECK`, and `CPUFREQ_ARCH_CUR_FREQ`.

## Control Flow
- The file is a linear architecture menu sourced from the top-level cpufreq Kconfig when `X86` is set.
- Each `config` block defines dependencies, sometimes selects core subsystems or governors, and includes driver-specific help text.
- Some entries layer on top of others: for example `X86_AMD_PSTATE_DEFAULT_MODE` depends on `X86_AMD_PSTATE`, while `X86_ACPI_CPUFREQ_CPB` depends on `X86_ACPI_CPUFREQ && CPU_SUP_AMD`.
- Near the end, a `"shared options"` comment introduces reusable support symbols and compatibility behavior.

## Dependencies
- Depends on x86 architecture symbols plus common kernel facilities like `ACPI`, `ACPI_PROCESSOR`, `SMP`, `CPU_SUP_AMD`, and `PCI`.
- Feeds object selection in `drivers/cpufreq/Makefile`, including special multi-object handling for `amd_pstate`.
- Ultimately sits under the top-level `CPU_FREQ` menu.

## Integration Points
- Several symbols select cpufreq governors directly, especially `X86_INTEL_PSTATE` and `X86_AMD_PSTATE`, influencing policy availability from Kconfig rather than runtime only.
- `X86_AMD_PSTATE_UT` is a notable integration point with testing, declaring an explicit selftest module for the AMD pstate driver.
- Legacy driver options coexist with modern ones, and the Makefile link-order comments show that Kconfig choices here interact with runtime driver preference rules.

## Risks
- The menu contains both current and deprecated drivers; selecting the wrong legacy option can produce inferior or dangerous behavior, explicitly called out for `X86_E_POWERSAVER` and `X86_P4_CLOCKMOD`.
- Multiple overlapping drivers can target similar hardware families, so dependency and link-order interactions matter for which driver actually binds.
- Some options exist mainly for compatibility or diagnostic purposes, which increases the chance of kernels carrying low-value legacy code if configuration hygiene is poor.

## Test/Build Signals
- Main build signal is successful object selection and linking in `drivers/cpufreq/Makefile`.
- `X86_AMD_PSTATE_UT` is the clearest explicit test hook in the listed cpufreq files.
- Help text points to cpufreq and amd-pstate documentation for expected runtime behavior.

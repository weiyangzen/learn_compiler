# Research: sources/linux/drivers/acpi/arm64/thermal_cpufreq.c

## Purpose
This file provides an arm64 ACPI hook that adjusts the CPU thermal frequency-reduction percentage for a specific SoC, NVIDIA Tegra241.

## Important APIs/data structures
- `acpi_arch_thermal_cpufreq_pctg()` is the only API and is exported with `EXPORT_SYMBOL_GPL`.
- The only local constant is `SMCCC_SOC_ID_T241`.

## Control flow
- The function reads the SoC ID through `arm_smccc_get_soc_id_version()`.
- If the ID matches Tegra241, it returns `5`, indicating a 5% thermal reduction percentage; otherwise it returns `0` for default behavior.

## Dependencies
- Depends on ACPI arm64 internals through `../internal.h` and on the SMCCC SoC ID helper.

## Integration points
- Acts as an architecture-specific policy hook for ACPI thermal cpufreq logic elsewhere in the ACPI subsystem.

## Risks
- The behavior is entirely keyed off one hard-coded SoC identifier; any future variants require source updates.
- If SMCCC SoC identification is unavailable or changes semantics, the hook may silently fall back to default behavior.

## Test/build signals
- Since the file is always built in this subtree, compile success is the main build signal.
- Runtime verification is straightforward: Tegra241 platforms should observe a 5% thermal reduction result from callers of the exported hook.

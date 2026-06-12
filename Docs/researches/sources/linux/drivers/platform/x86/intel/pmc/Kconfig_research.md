# Research: sources/linux/drivers/platform/x86/intel/pmc/Kconfig

## Purpose
This Kconfig file exposes Intel PMC Core support and the hidden SSRAM telemetry helper used by the PMC stack.

## Important APIs/Data Structures
`INTEL_PMC_CORE` is a tristate depending on PCI, ACPI, and Intel PMT telemetry, and selecting `INTEL_PMC_SSRAM_TELEMETRY`. `INTEL_PMC_SSRAM_TELEMETRY` is a hidden tristate.

## Control Flow
When PMC Core is selected, the local Makefile builds the main PMC core, platform driver, and SSRAM telemetry object selected through the hidden symbol.

## Dependencies
PMC Core depends on PCI enumeration, ACPI platform data, and telemetry infrastructure. The selected SSRAM telemetry symbol ensures related telemetry support is available with PMC Core.

## Integration Points
The help text describes debug and power-management features such as SLP_S0 residency, IP power gating, LTR ignore/show, low-power mode registers, and SLPS0 quirks.

## Risks
The dependency on `INTEL_PMT_TELEMETRY` means PMC Core cannot be enabled without PMT telemetry support, even for systems where only basic PMC features are wanted. Hidden telemetry selection adds build surface automatically.

## Test/Build Signals
Expected build outputs are `intel_pmc_core`, `intel_pmc_core_pltdrv`, and `intel_pmc_ssram_telemetry` objects when the main symbol is enabled.

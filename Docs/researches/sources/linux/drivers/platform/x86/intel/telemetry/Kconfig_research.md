# Research: sources/linux/drivers/platform/x86/intel/telemetry/Kconfig

## Purpose
Defines the legacy Intel SoC Telemetry driver configuration option.

## Important APIs/Data Structures
`CONFIG_INTEL_TELEMETRY` is a tristate option named "Intel SoC Telemetry driver". It depends on `X86_64`, `MFD_INTEL_PMC_BXT`, and `INTEL_PUNIT_IPC`.

## Control Flow
Kconfig selection controls whether the telemetry core, platform driver, and debugfs modules from the local Makefile are built. The dependencies ensure the PMC and P-Unit IPC infrastructure required by the platform driver is available.

## Dependencies
Depends on the Kconfig system, x86-64 builds, Broxton PMC MFD support, and Intel P-Unit IPC.

## Integration Points
Feeds `telemetry/Makefile`, which builds `intel_telemetry_core`, `intel_telemetry_pltdrv`, and `intel_telemetry_debugfs` when enabled.

## Risks
The option covers several modules with different runtime roles. If P-Unit IPC is disabled, the platform driver's IOSS path cannot build, so telemetry as a whole is unavailable.

## Test/Build Signals
Build signals are the presence of the three telemetry modules/objects under `CONFIG_INTEL_TELEMETRY`. Configuration tests should verify unmet dependencies hide or reject the option.

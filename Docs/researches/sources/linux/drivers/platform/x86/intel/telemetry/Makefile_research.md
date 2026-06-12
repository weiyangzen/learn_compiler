# Research: sources/linux/drivers/platform/x86/intel/telemetry/Makefile

## Purpose
Builds the legacy Intel SoC Telemetry core, platform driver, and debugfs interface.

## Important APIs/Data Structures
Defines three module objects: `intel_telemetry_core-y := core.o`, `intel_telemetry_pltdrv-y := pltdrv.o`, and `intel_telemetry_debugfs-y := debugfs.o`, each selected by `CONFIG_INTEL_TELEMETRY`.

## Control Flow
Kbuild compiles all three modules/objects whenever the telemetry Kconfig option is enabled. Runtime ordering is handled by module init functions in the individual files rather than this Makefile.

## Dependencies
Depends on `CONFIG_INTEL_TELEMETRY` and on exported symbols between telemetry core, platform, and debugfs files.

## Integration Points
The core exports the generic telemetry API, the platform driver registers hardware ops and platform data, and the debugfs module consumes those APIs for user-visible telemetry reports.

## Risks
Because the pieces are built as separate modules, load ordering and exported symbol availability matter. Debugfs can initialize before platform ops are ready and must tolerate default core stubs.

## Test/Build Signals
Build output should include `intel_telemetry_core`, `intel_telemetry_pltdrv`, and `intel_telemetry_debugfs`. Modpost catches missing exported telemetry APIs.

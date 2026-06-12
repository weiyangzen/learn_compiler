# Research: sources/linux/arch/x86/include/asm/intel_telemetry.h

## Purpose
Defines the platform telemetry data structures and operation table for Intel SoC telemetry event configuration, event-name mapping, trace verbosity, and event-log reads.

## Important APIs/Data Structures
- Exported or inline routines: `telemetry_clear_pltdata`, `telemetry_get_pltdata`
- Key data structures: structs `telemetry_evtlog`, `telemetry_evtconfig`, `telemetry_evtmap`, `telemetry_unit_config`, `telemetry_plt_config`, `mutex`, `intel_pmc_dev`, `intel_scu_ipc_dev`, `telemetry_core_ops`; enums `telemetry_unit`.
- Important macros/constants: `INTEL_TELEMETRY_H`, `TELEM_MAX_EVENTS_SRAM`, `TELEM_MAX_OS_ALLOCATED_EVENTS`

## Control Flow
A platform registers `telemetry_core_ops` and `telemetry_plt_config`, after which callers use the exported API to look up event names, read logs, and control verbosity for each telemetry unit.

## Dependencies
- Direct includes: `<linux/platform_data/x86/intel_scu_ipc.h>`.
- Build signal from the file itself: approximately 102 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Bridges platform-specific PMC/SCU accessors with a common telemetry core API for PSS and IOSS telemetry units.

## Risks
Telemetry is less critical than entry code, but the API manages shared platform state and locks. Incorrect event-array sizing or operation wiring can corrupt logs or expose inconsistent readings.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.

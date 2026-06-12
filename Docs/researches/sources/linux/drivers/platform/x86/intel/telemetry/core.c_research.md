# Research: sources/linux/drivers/platform/x86/intel/telemetry/core.c

## Purpose
Provides the legacy Intel SoC Telemetry core API, default stubs, platform-data registration, and event-name lookup helpers shared by the platform driver and debugfs interface.

## Important APIs/Data Structures
`struct telemetry_core_config` stores current ops and platform config. Default ops return `-EINVAL` until a platform driver registers real ops. Exported APIs include `telemetry_read_events()`, `telemetry_read_eventlog()`, `telemetry_raw_read_eventlog()`, trace verbosity get/set functions, `telemetry_set_pltdata()`, `telemetry_clear_pltdata()`, `telemetry_get_pltdata()`, and `telemetry_get_evtname()`.

## Control Flow
Module init installs default platform ops/config. Platform probe calls `telemetry_set_pltdata()` with real callbacks and event maps. Public read/control APIs validate unit ids and callback pointers before delegating. Event-name lookup switches between PSS and IOSS event maps based on telemetry unit.

## Dependencies
Uses the legacy Intel telemetry headers, module exports, string comparison, and platform config structures populated by `pltdrv.c`.

## Integration Points
`pltdrv.c` registers hardware operations through this core. `debugfs.c` consumes read and verbosity APIs and uses event-name lookup to render decoded logs.

## Risks
The global config has no explicit locking in this file, so module load/unload ordering matters. Default stubs return generic `-EINVAL`, which can make "platform not ready" indistinguishable from bad arguments.

## Test/Build Signals
Build verifies exported telemetry API prototypes. Runtime signals include successful `telemetry_set_pltdata()`, debugfs calls returning real data instead of `-EINVAL`, and correct event-name strings for known event ids.

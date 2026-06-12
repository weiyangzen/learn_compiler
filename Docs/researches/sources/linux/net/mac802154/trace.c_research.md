# Research: sources/linux/net/mac802154/trace.c

## Purpose
`trace.c` instantiates mac802154 tracepoints declared in `trace.h`.

## Important APIs/Data Structures
- Defines `CREATE_TRACE_POINTS` before including `trace.h`, which causes tracepoint storage and registration code to be generated.
- Includes `driver-ops.h` and cfg802154 headers so tracepoint prototypes have complete types.

## Control Flow
- There is no runtime control flow beyond tracepoint instantiation at build/module load.
- The code is excluded for sparse checker builds through `#ifndef __CHECKER__`.

## Dependencies
- Depends on Linux tracepoint infrastructure and `trace.h`.
- Pulls in cfg802154/mac802154 driver operation type definitions.

## Integration Points
- Driver-operation wrappers and scan code can emit tracepoints defined in `trace.h`.
- This file must be compiled once in the mac802154 object set to avoid unresolved tracepoint symbols.

## Risks
- Multiple files defining `CREATE_TRACE_POINTS` for the same trace system would create duplicate definitions; this file centralizes it.
- Excluding under `__CHECKER__` means sparse will not validate the generated tracepoint body here.

## Test/Build Signals
- Build success confirms tracepoint definitions and include paths.
- Runtime signal is availability of `mac802154` trace events under kernel tracing facilities.

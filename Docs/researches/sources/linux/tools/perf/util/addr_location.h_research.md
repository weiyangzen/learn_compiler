# Research: sources/linux/tools/perf/util/addr_location.h

## Purpose

Defines `struct addr_location` and declares its lifecycle helpers.

## Important APIs/Data Structures

`struct addr_location` stores resolved thread, map, symbol, source line, address, level, CPU mode, filter flags, CPU, socket, bounded parallelism, and latency. Declares init, exit, and copy helpers.

## Control Flow

Callers initialize before sample resolution, use/populate fields, and call exit when done to release references.

## Dependencies

Includes Linux integer types and forward-declares perf thread/maps/map/symbol types.

## Integration Points

Shared by event processing, hist accumulation, annotation, and sample-resolution paths.

## Risks

Mixed owned and borrowed fields require callers to know that thread/map are refcounted but symbol/srcline are not managed here.

## Test/Build Signals

Compile all users and run sample-processing tests with map/thread reference tracking.

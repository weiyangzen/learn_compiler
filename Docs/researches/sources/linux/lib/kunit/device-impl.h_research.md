# Research: sources/linux/lib/kunit/device-impl.h

## Purpose
This internal header declares KUnit fake-bus lifecycle helpers used by the KUnit device implementation.

## Important APIs and Data Structures
- `kunit_bus_init()` registers the KUnit bus and root device.
- `kunit_bus_shutdown()` unregisters the KUnit bus and root device.

## Control Flow
The header has no runtime control flow. It only supplies prototypes and include guards for internal KUnit device code.

## Dependencies
The header has no external includes and relies on the implementation file for Linux device model dependencies.

## Integration Points
`device.c` implements these functions, and KUnit core startup/shutdown code can call them through this internal interface.

## Risks
The functions are for internal use only; external callers would couple themselves to KUnit's fake-device bus implementation details.

## Test/Build Signals
Build validation comes from compiling `device.c` and any KUnit core code that includes this header. Runtime signals are successful bus registration and shutdown in KUnit initialization paths.

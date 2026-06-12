# Research: sources/linux/include/linux/sched/posix-timers.h

## Purpose
Compatibility forwarding header for POSIX timer declarations.

## Important APIs/Data Structures
No local declarations are defined. It includes `linux/posix-timers.h`, which contains the actual timer APIs and data structures.

## Control Flow
Only preprocessor forwarding occurs.

## Dependencies
Depends entirely on `linux/posix-timers.h`.

## Integration Points
Preserves include compatibility for code that historically reached POSIX timer types through a sched subheader.

## Risks
The header adds no scheduler-specific abstraction; users relying on it for narrow dependencies still get whatever `linux/posix-timers.h` provides.

## Test/Build Signals
Build signal is successful compilation of legacy include sites with POSIX timer configs enabled and disabled.

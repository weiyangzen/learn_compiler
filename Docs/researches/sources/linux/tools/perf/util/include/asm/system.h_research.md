# Research: sources/linux/tools/perf/util/include/asm/system.h

## Purpose
This is an empty compatibility header for kernel-style `<asm/system.h>` includes in the perf tools environment.

## Important APIs/Data Structures
The file provides no declarations, macros, or types.

## Control Flow
There is no runtime or preprocessing control flow.

## Dependencies
The file has no includes and no direct dependencies.

## Integration Points
It allows imported or shared code with legacy `asm/system.h` includes to compile under perf's user-space include paths when no actual system macros are needed.

## Risks
The risk is silent incompatibility if future imported code expects barriers, CPU helpers, or low-level system macros from this header. Since it is empty, such dependencies must be supplied elsewhere or added explicitly.

## Test/Build Signals
Only compile coverage is meaningful. There is no testable behavior inside the file.

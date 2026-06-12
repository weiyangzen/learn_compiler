# Research: sources/linux/tools/testing/selftests/powerpc/security/Makefile

## Purpose
Build definition for PowerPC security selftests and their shared branch-loop assembly helper. This file has 19 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Make variables and target lists define which binaries or helper objects are built for the selftest directory.

## Control Flow
The make logic is evaluated by the kselftest build system. It declares test programs, helper objects, compiler flags, and clean outputs; no runtime control flow is present.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
incorrect target lists or flags can silently skip architecture-specific coverage.

## Test/Build Signals
Successful `make` in this directory should produce the declared kselftest binaries and helper objects with the listed CFLAGS/ASFLAGS.

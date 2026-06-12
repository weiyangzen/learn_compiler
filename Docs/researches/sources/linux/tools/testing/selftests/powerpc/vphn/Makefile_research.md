# Research: sources/linux/tools/testing/selftests/powerpc/vphn/Makefile

## Purpose
Build definition for VPHN tests, forcing 64-bit compilation and local include paths. This file has 11 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Make variables and target lists define which binaries or helper objects are built for the selftest directory.

## Control Flow
The make logic is evaluated by the kselftest build system. It declares test programs, helper objects, compiler flags, and clean outputs; no runtime control flow is present.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: VPHN constants and 64-bit PowerPC build assumptions.

## Integration Points
Integrates with VPHN topology tests by providing build settings or the public constants used by associativity-query code.

## Risks
incorrect target lists or flags can silently skip architecture-specific coverage.

## Test/Build Signals
Successful `make` in this directory should produce the declared kselftest binaries and helper objects with the listed CFLAGS/ASFLAGS.

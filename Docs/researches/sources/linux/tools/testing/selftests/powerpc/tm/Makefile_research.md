# Research: sources/linux/tools/testing/selftests/powerpc/tm/Makefile

## Purpose
Build definition for the PowerPC transactional memory selftest suite and shared assembly objects. This file has 33 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Make variables and target lists define which binaries or helper objects are built for the selftest directory.

## Control Flow
The make logic is evaluated by the kselftest build system. It declares test programs, helper objects, compiler flags, and clean outputs; no runtime control flow is present.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; incorrect target lists or flags can silently skip architecture-specific coverage.

## Test/Build Signals
Successful `make` in this directory should produce the declared kselftest binaries and helper objects with the listed CFLAGS/ASFLAGS.

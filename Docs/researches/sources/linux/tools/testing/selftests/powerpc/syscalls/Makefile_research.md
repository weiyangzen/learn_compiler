# Research: sources/linux/tools/testing/selftests/powerpc/syscalls/Makefile

## Purpose
Build definition for PowerPC syscall ABI tests that need kernel headers. This file has 10 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Make variables and target lists define which binaries or helper objects are built for the selftest directory.

## Control Flow
The make logic is evaluated by the kselftest build system. It declares test programs, helper objects, compiler flags, and clean outputs; no runtime control flow is present.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: PowerPC syscall numbers and kernel interfaces exposed through headers or procfs.

## Integration Points
Integrates with the syscall kselftest group and kernel ABI entry points, using direct syscall invocation to avoid libc wrappers hiding architecture behavior.

## Risks
incorrect target lists or flags can silently skip architecture-specific coverage.

## Test/Build Signals
Successful `make` in this directory should produce the declared kselftest binaries and helper objects with the listed CFLAGS/ASFLAGS.

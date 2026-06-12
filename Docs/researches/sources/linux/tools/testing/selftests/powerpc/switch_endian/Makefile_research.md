# Research: sources/linux/tools/testing/selftests/powerpc/switch_endian/Makefile

## Purpose
Build rule for the switch-endian assembly selftest, including generation of a byte-reversed check fragment. This file has 19 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Make variables and target lists define which binaries or helper objects are built for the selftest directory.

## Control Flow
The make logic is evaluated by the kselftest build system. It declares test programs, helper objects, compiler flags, and clean outputs; no runtime control flow is present.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: PowerPC assembler macros and the `switch_endian` syscall number.

## Integration Points
Integrates as a low-level assembly kselftest where generated reversed instruction bytes and common syscall definitions must match the PowerPC endian-switch ABI.

## Risks
incorrect target lists or flags can silently skip architecture-specific coverage.

## Test/Build Signals
Successful `make` in this directory should produce the declared kselftest binaries and helper objects with the listed CFLAGS/ASFLAGS.

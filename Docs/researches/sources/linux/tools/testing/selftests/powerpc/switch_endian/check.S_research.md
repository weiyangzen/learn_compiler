# Research: sources/linux/tools/testing/selftests/powerpc/switch_endian/check.S

## Purpose
Assembly check block that validates execution after endian switching by comparing instruction/data expectations. This file has 101 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
This file is mostly declarative; its important surface is the small set of macros included by neighboring assembly or build rules.

## Control Flow
Assembly entry points are reached from C harnesses or process startup. The code uses PowerPC instructions directly, branches through labeled blocks, and returns or exits through the ABI expected by the caller.

## Dependencies
Explicit includes/imports: `common.h`. Additional dependencies: PowerPC assembler macros and the `switch_endian` syscall number.

## Integration Points
Integrates as a low-level assembly kselftest where generated reversed instruction bytes and common syscall definitions must match the PowerPC endian-switch ABI.

## Risks
assembly depends on exact PowerPC instruction encoding, register conventions, and build flags.

## Test/Build Signals
Assembler and linker success confirm symbol compatibility; runtime signal comes from the C harness or startup wrapper that calls these labels.

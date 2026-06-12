# Research: sources/linux/tools/testing/selftests/powerpc/stringloops/memcmp_64.S

## Purpose
PowerPC assembly implementation under test for memcmp, wired into the selftest as test_memcmp. This file has 638 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `memcmp`. Key macros/constants: `off8`, `off16`, `off24`, `rA`, `rB`, `rC`, `rD`, `rE`, `rF`, `rG`, `rH`, `LH`, `LW`, `LD`.

## Control Flow
Assembly entry points are reached from C harnesses or process startup. The code uses PowerPC instructions directly, branches through labeled blocks, and returns or exits through the ABI expected by the caller.

## Dependencies
Explicit includes/imports: `linux/export.h`, `asm/ppc_asm.h`, `asm/ppc-opcode.h`. Additional dependencies: local assembly compatibility shims and libc reference string routines.

## Integration Points
Integrates imported PowerPC string assembly with C comparison harnesses so optimized routines can be checked against libc semantics under kselftest.

## Risks
assembly depends on exact PowerPC instruction encoding, register conventions, and build flags; randomized buffers and page-boundary cases must avoid undefined reads while still covering alignment edges.

## Test/Build Signals
Assembler and linker success confirm symbol compatibility; runtime signal comes from the C harness or startup wrapper that calls these labels. Feature probes may skip on unsupported hardware or kernel configuration.

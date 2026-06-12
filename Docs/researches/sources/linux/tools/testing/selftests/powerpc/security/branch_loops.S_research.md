# Research: sources/linux/tools/testing/selftests/powerpc/security/branch_loops.S

## Purpose
Assembly workloads that generate predictable and indirect branch patterns for Spectre v2 mitigation measurement. This file has 82 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `pattern_cache_loop`, `indirect_branch_loop`. Key macros/constants: `ITER_SHIFT`.

## Control Flow
Assembly entry points are reached from C harnesses or process startup. The code uses PowerPC instructions directly, branches through labeled blocks, and returns or exits through the ABI expected by the caller.

## Dependencies
Explicit includes/imports: `ppc-asm.h`. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
assembly depends on exact PowerPC instruction encoding, register conventions, and build flags.

## Test/Build Signals
Assembler and linker success confirm symbol compatibility; runtime signal comes from the C harness or startup wrapper that calls these labels.

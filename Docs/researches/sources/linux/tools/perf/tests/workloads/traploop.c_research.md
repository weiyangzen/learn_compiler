# Research: sources/linux/tools/perf/tests/workloads/traploop.c

## Purpose
This workload repeatedly executes a trap-inducing instruction on AArch64 so perf tests can observe trap/exception behavior. On other architectures it degrades to an empty loop.

## Important APIs/data structures
`BENCH_RUNS` defines the default loop count. `trap_bench()` contains AArch64 inline assembly reading `ID_AA64ISAR0_EL1`; non-AArch64 builds define it as an empty function. `traploop()` is the workload entry.

## Control flow
`traploop()` parses an optional loop count and calls `trap_bench()` in a `for` loop. On AArch64, each call executes the system register read annotated as `TRAP + ERET`.

## Dependencies
The file depends on architecture-specific inline assembly for AArch64, `atoi()`, and perf workload registration.

## Integration points
Perf tests can run this workload to generate repeated exception/trap transitions on AArch64. The same workload name remains buildable elsewhere even though it does not generate traps there.

## Risks
Behavior differs substantially by architecture. The empty non-AArch64 implementation may be optimized heavily and is not useful for trap sampling. The default loop count is finite, so very short runs may produce limited samples.

## Test/build signals
Build success confirms conditional assembly is accepted for the target. Runtime success is loop completion with return `0`.

# Research: sources/linux/arch/arm64/include/asm/numa.h

## Purpose
Provides the arm64 NUMA include wrapper, inheriting architecture topology definitions and the generic NUMA API without adding extra arm64-specific policy.

## Important APIs/Data Structures
The only interfaces are the transitive includes of `asm/topology.h` and `asm-generic/numa.h`.

## Control Flow
No runtime flow exists here; it simply selects the arm64 topology view and the generic NUMA helpers.

## Dependencies
Depends on the topology header and generic NUMA implementation.

## Integration Points
Acts as the architecture-specific include point for NUMA-aware core kernel code on arm64.

## Risks
Low local risk, but include-order or topology mismatches would affect NUMA placement and node accounting broadly.

## Test/Build Signals
Signals are successful NUMA builds and correct exposure of arm64 node/topology information.

# Research: sources/linux/tools/power/cpupower/utils/helpers/bitmask.h

## Purpose
This header declares cpupower's embedded bitmask abstraction. It provides the type and API used for global CPU selection and online/offline CPU tracking.

## Important APIs/Data Structures
`struct bitmask` stores the number of addressable bits and an `unsigned long *maskp` backing array. The declared APIs allocate/free masks, set or clear bits/all bits, find first/next/last set bits, test clear or single-bit state, parse list syntax, and format list syntax.

## Control Flow
The header has no runtime flow. It defines the operations implemented in `bitmask.c` and expected by cpupower command code.

## Dependencies
There are no includes; the header intentionally keeps the structure simple and independent. Consumers must include standard headers themselves if needed.

## Integration Points
`cpupower.c`, `misc.c`, cpufreq commands, cpuidle commands, and monitor code use this API through either this header or `helpers.h`.

## Risks
The structure fields are public, so callers can directly inspect or corrupt internals. There is no explicit capacity or null-check contract in the header, and many callers assume successful allocation.

## Test/Build Signals
A successful build confirms all bitmask consumers share the same declaration. Behavioral tests are in `bitmask.c` consumers: CPU list parsing, selected CPU iteration, and online/offline display.

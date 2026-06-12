# Research: sources/linux/tools/perf/perf.h

## Purpose
`perf.h` is a small shared header for perf-wide constants and affinity selection values. It supplies a maximum CPU count constant and a common enum used by code that needs to describe whether work is scoped system-wide, by NUMA node, or by CPU.

## Important APIs/Data Structures
The file defines `MAX_NR_CPUS` as `4096`. It also defines `enum perf_affinity` with `PERF_AFFINITY_SYS`, `PERF_AFFINITY_NODE`, `PERF_AFFINITY_CPU`, and `PERF_AFFINITY_MAX`. The include guard is `_PERF_PERF_H` and the license tag is GPL-2.0.

## Control Flow
There is no runtime control flow. The header participates at compile time by making constants and enum values available to C translation units that include it.

## Dependencies
The header has no include dependencies of its own. Consumers depend on the enum numeric ordering starting at system scope and ending at `PERF_AFFINITY_MAX` as a sentinel-like upper bound.

## Integration Points
`perf.c` includes this header, and other perf components can include it when they need the shared CPU limit or affinity model. The enum provides a common vocabulary for command options and utility code that bind measurements or workers to system, node, or CPU scopes.

## Risks
Changing `MAX_NR_CPUS` can affect array sizing and assumptions in consumers. Reordering or renaming `enum perf_affinity` values can break switch statements, serialized values, or validation that compares against `PERF_AFFINITY_MAX`.

## Test/Build Signals
The main signal is that all perf C files including this header compile cleanly. Runtime coverage comes indirectly from perf commands that exercise CPU or NUMA affinity handling and from builds that warn on missing enum cases.

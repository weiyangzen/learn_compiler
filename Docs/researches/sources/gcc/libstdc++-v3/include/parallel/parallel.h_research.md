# Research: sources/gcc/libstdc++-v3/include/parallel/parallel.h

## Purpose
This header is the end-user aggregation point for GNU libstdc++ parallel mode configuration. It does not implement algorithms itself; it centralizes the compile-time and run-time control surface needed by other parallel headers.

## Important APIs/Data Structures
- Include surface only: `parallel/features.h`, `parallel/compiletime_settings.h`, `parallel/types.h`, `parallel/tags.h`, and `parallel/settings.h`.
- The effective public contract is the set of enums, tags, feature toggles, and settings objects brought in transitively.

## Control Flow
There is no executable control flow in this file. Inclusion is the only action:
1. Feature macros are loaded.
2. Compile-time settings are loaded.
3. Core types, algorithm-selection tags, and run-time settings become visible.

## Dependencies
- Direct dependencies are all internal parallel-mode headers.
- It relies on those headers to define thread counts, algorithm enums, OpenMP-facing tags, and configuration heuristics.

## Integration Points
- Included by algorithm headers such as `partial_sum.h`, `partition.h`, `sort.h`, and `workstealing.h`.
- Serves as the stable include that user code or higher-level libstdc++ headers can use instead of importing individual tuning headers one by one.

## Risks
- Because it is a broad umbrella include, any change to transitive includes can affect compile times, macro visibility, or API availability across the whole parallel subsystem.
- It is configuration-heavy; accidental ordering dependencies in the included headers would surface here first.

## Test/Build Signals
- Header-only wrapper with no executable logic.
- Build success mainly depends on transitive headers remaining self-consistent.
- Its existence signals that the parallel extension expects inclusion-based configuration rather than a compiled runtime entry point.

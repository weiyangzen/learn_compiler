# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/AArch64CPUFeatures.inc

## Purpose
Defines the canonical AArch64 function multiversioning feature list used to assign stable bit positions for runtime feature tests.

## Important APIs/Data Structures
The central data structure is the `AARCH64_FMV_FEATURE` macro table. Consumers define that macro to emit enum entries, string tables, or bit masks; this file supplies feature names and ordering.

## Control Flow
There is no executable control flow. Inclusion expands the feature table exactly once under `AARCH64_CPU_FEATURES_INC_H` guards.

## Dependencies
No includes. It is consumed by `aarch64.h` and related AArch64 cpu-model code.

## Integration Points
This file is the integration contract between feature-detection code and compiler-generated FMV feature bits.

## Risks
Reordering entries is risky because it changes the meaning of persisted bit positions in `__aarch64_cpu_features`. Adding features requires all platform detectors to understand the new bit or leave it clear deliberately.

## Test/Build Signals
Build signal is preprocessor inclusion without duplicate definitions. Tests should confirm generated feature enum values match compiler expectations for FMV dispatch.

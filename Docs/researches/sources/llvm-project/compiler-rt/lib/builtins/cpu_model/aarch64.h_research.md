# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64.h

## Purpose
Provides shared declarations and feature-index definitions for the AArch64 CPU model implementation.

## Important APIs/Data Structures
Includes `cpu_model.h` and `AArch64CPUFeatures.inc`. It declares or defines the feature-bit enum used to address `__aarch64_cpu_features.features`.

## Control Flow
There is no runtime control flow; the header expands the feature table and exposes common declarations to `.c` and `.inc` implementation files.

## Dependencies
Depends only on listed cpu-model headers/includes.

## Integration Points
Included by `aarch64.c` before platform fragments so all detectors use the same bit positions and constructor attributes.

## Risks
Header drift can desynchronize detector code from compiler-generated feature tests. Include guard behavior matters because the feature macro table is meant for controlled expansion.

## Test/Build Signals
Build signal is successful inclusion in AArch64 cpu-model sources. Tests are indirect through platform feature detection and FMV dispatch bit checks.

# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/iossim.txt

## Purpose
This generic iOS simulator Darwin exclusion manifest removes `apple_versioning` from simulator builtins slices.

## Important APIs/Data Structures
The manifest has one symbol entry: `apple_versioning`.

## Control Flow
There is no runtime flow. The Darwin builtins build applies this data file as a generic simulator filter.

## Dependencies
It depends on Apple-specific builtins filtering and simulator slice composition.

## Integration Points
It combines with architecture-specific simulator manifests such as `iossim-i386.txt` and `iossim-x86_64.txt`.

## Risks
Generic simulator exclusions affect multiple architectures. Incorrectly changing this can alter all simulator builtins archives.

## Test/Build Signals
Simulator builtins archives should omit `apple_versioning`, and CMake should reconfigure when the file changes.

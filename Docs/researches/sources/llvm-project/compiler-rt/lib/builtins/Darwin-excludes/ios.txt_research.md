# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/ios.txt

## Purpose
This generic iOS Darwin exclusion manifest removes `apple_versioning` from iOS builtins slices.

## Important APIs/Data Structures
The file contains a single symbol name: `apple_versioning`.

## Control Flow
There is no runtime control flow. The Darwin builtins build reads the single-entry manifest and filters the matching builtin.

## Dependencies
It depends on Apple-specific builtins filtering and the `apple_versioning` builtin source/symbol naming convention.

## Integration Points
This generic iOS exclusion can combine with architecture-specific manifests such as `ios-armv7.txt` or `ios7-arm64.txt`.

## Risks
Because the list is broad, changing it affects all matching iOS slices. Accidentally including `apple_versioning` could conflict with Darwin versioning expectations.

## Test/Build Signals
Darwin iOS builtins archives should omit `apple_versioning`, and CMake should reconfigure after edits to this manifest.

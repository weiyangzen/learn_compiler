# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/ios6-armv7.txt

## Purpose
This manifest excludes a large set of builtins for the Darwin iOS 6 armv7 slice, reflecting routines supplied by that older platform/runtime combination.

## Important APIs/Data Structures
The newline-delimited list includes integer arithmetic helpers, soft-float and VFP variants, complex arithmetic helpers, compare helpers, power helpers, unwind personality `gcc_personality_sj0`, and division/modulo helpers.

## Control Flow
There is no runtime flow. The Darwin build consumes the manifest as a filter over candidate builtin symbols for the iOS 6 armv7 archive.

## Dependencies
It depends on Darwin builtins filtering, compiler-rt builtin source naming, and platform ABI knowledge for iOS 6 on armv7.

## Integration Points
The file is tracked by `Darwin-excludes/CMakeLists.txt` and is used when Apple builtins are produced from the parent builtins CMake.

## Risks
Older deployment-target manifests are easy to regress because current hosts may not exercise them. Removing exclusions can introduce duplicate symbols with libSystem; adding exclusions can break links on old deployment targets.

## Test/Build Signals
Targeted Darwin iOS 6 armv7 builtins builds and archive symbol inspection should confirm the listed routines are absent while compiler-rt builtins tests still link.

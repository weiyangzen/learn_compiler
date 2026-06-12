# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/ios6-armv7s.txt

## Purpose
This manifest excludes builtin routines for the Darwin iOS 6 armv7s slice. It mirrors the armv7 iOS 6 exclusion set for the closely related architecture.

## Important APIs/Data Structures
The list contains 120 symbol names covering integer helpers, VFP and non-VFP floating-point helpers, complex arithmetic helpers, compare helpers, power helpers, division/modulo helpers, and `gcc_personality_sj0`.

## Control Flow
The file has no execution flow. Apple builtins build logic treats it as data for filtering the iOS 6 armv7s archive contents.

## Dependencies
It depends on Darwin builtins CMake support and accurate symbol availability knowledge for iOS 6 armv7s.

## Integration Points
It is tracked for CMake reconfiguration by the `Darwin-excludes` subdirectory and participates in Apple-specific builtins generation.

## Risks
The armv7 and armv7s iOS 6 lists must remain intentionally aligned or intentionally divergent. Incorrect edits can cause missing symbols or duplicate definitions on old deployment targets.

## Test/Build Signals
Building and inspecting the iOS 6 armv7s builtins archive should show listed symbols excluded, with target link tests still passing.

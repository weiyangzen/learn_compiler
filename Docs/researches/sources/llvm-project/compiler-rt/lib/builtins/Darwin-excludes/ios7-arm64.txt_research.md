# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/ios7-arm64.txt

## Purpose
This manifest excludes builtins for the Darwin iOS 7 arm64 slice where platform libraries provide or supersede selected helpers.

## Important APIs/Data Structures
The file lists 16 symbols, mostly 128-bit integer conversion/division helpers, `gcc_personality_v0`, and power helpers `powidf2` and `powisf2`.

## Control Flow
There is no runtime control flow. The manifest filters candidate builtins for the iOS 7 arm64 Darwin build.

## Dependencies
It depends on Apple builtins filtering and platform ABI knowledge for early arm64 iOS.

## Integration Points
The file is part of the Darwin exclusion set added by the parent builtins CMake file on Apple builds.

## Risks
Arm64 deployment target behavior differs from 32-bit ARM lists. Over-broad exclusions can remove required helpers; under-exclusion can conflict with platform libraries.

## Test/Build Signals
An iOS 7 arm64 builtins archive should omit these symbols and still satisfy target link tests.

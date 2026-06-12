# Research: sources/llvm-project/bolt/unittests/Passes/CMakeLists.txt

## Purpose
This CMake file builds the BOLT pass unit-test executable.

## Important APIs/data structures
It sets link components, declares `PassTests` from `LivenessAnalysis.cpp` and `PointerAuthCFIFixup.cpp`, links BOLT core/rewrite/passes/profile/utils, and defines target availability macros.

## Control flow
CMake declares the test target, links required libraries, then loops over `BOLT_TARGETS_TO_BUILD` to include target source and binary directories and add uppercase availability definitions.

## Dependencies
It depends on LLVM DWARF/Object/MC, configured target backends, BOLT pass libraries, and the parent `add_bolt_unittest` helper.

## Integration points
The availability macros determine which architecture-specific pass tests instantiate.

## Risks
Pass tests often require target-specific MC headers; include directory drift can break builds for enabled targets.

## Test/build signals
Successful build produces `PassTests` with tests for configured architectures.

# Research: sources/llvm-project/bolt/unittests/Core/CMakeLists.txt

## Purpose
This CMake file builds the BOLT Core unit-test executable.

## Important APIs/data structures
It sets LLVM link components, calls `add_bolt_unittest(CoreTests ...)`, includes several C++ test files plus LLVM testing support `Error.cpp`, disables dylib LLVM linking, links BOLT core/rewrite/profile/utils, and defines per-target availability macros.

## Control flow
CMake declares link components, builds `CoreTests`, links required libraries, then loops over `BOLT_TARGETS_TO_BUILD` to include target directories and define macros such as `X86_AVAILABLE`.

## Dependencies
It depends on LLVM DebugInfoDWARF, Object, MC, target backends, BOLT libraries, and target-generated headers.

## Integration points
The availability macros gate architecture-specific gtests in Core test sources.

## Risks
Target include directories must match configured target names. The workaround inclusion of `Error.cpp` reflects linkage sensitivity with dynamic LLVM builds.

## Test/build signals
Successful build produces the `CoreTests` gtest binary with architecture-specific tests enabled for configured BOLT targets.

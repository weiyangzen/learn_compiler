# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/func-id-utils.cpp

## Purpose
Tests public XRay function ID enumeration and address lookup utilities.

## Important APIs/Data Structures
Uses `__xray_max_function_id`, `__xray_function_address`, instrumented `foo`/`bar`/`main`, and C++ sets/difference.

## Control Flow
The program gathers every function address by ID, verifies IDs map uniquely, and confirms all explicitly instrumented functions are present.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Function merging, index format changes, or address canonicalization could affect uniqueness assumptions.

## Test/Build Signals
RUN compiles normally and with `-fno-xray-function-index`, both with `patch_premain=false`.

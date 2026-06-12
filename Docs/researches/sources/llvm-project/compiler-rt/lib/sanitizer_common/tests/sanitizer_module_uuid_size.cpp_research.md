# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_module_uuid_size.cpp

## Purpose
This tiny test pins the expected `kModuleUUIDSize` constant for Apple and non-Apple sanitizer builds.

## Important APIs/Data Structures
It checks `__sanitizer::kModuleUUIDSize`, expecting 16 bytes on `SANITIZER_APPLE` and 32 bytes elsewhere.

## Control Flow
A single GoogleTest case selects the expected value with preprocessor conditionals and compares it to the runtime constant.

## Dependencies
The file includes sanitizer common definitions and GoogleTest.

## Integration Points
Module UUID size is consumed by loaded-module metadata and symbolization/procmaps code.

## Risks
Any platform change to module identifier width must update this test and callers together. The test is intentionally strict.

## Test/Build Signals
Passing indicates the module UUID ABI constant matches the build platform convention expected by sanitizer_common.

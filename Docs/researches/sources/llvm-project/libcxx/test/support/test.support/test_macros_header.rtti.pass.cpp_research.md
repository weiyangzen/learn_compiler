# Research: sources/llvm-project/libcxx/test/support/test.support/test_macros_header.rtti.pass.cpp

## Purpose
Verifies that `test_macros.h` does not define `TEST_HAS_NO_RTTI` when RTTI is enabled.

## Important APIs/Data Structures
Tests `TEST_HAS_NO_RTTI` using polymorphic classes `A` and `B` and a runtime `dynamic_cast`.

## Control Flow
The preprocessor rejects an unexpected macro definition. `main` dynamically allocates `B` through `A*`, performs a `dynamic_cast<B*>`, deletes the object, and returns success.

## Dependencies
Includes `test_macros.h`. Lit marks it unsupported under `no-rtti`.

## Integration Points
Confirms feature detection used by tests that need RTTI-specific assertions.

## Risks
The test assumes normal RTTI support and a conforming dynamic cast implementation.

## Test/Build Signals
Build and run success confirm enabled-RTTI configuration and macro state.

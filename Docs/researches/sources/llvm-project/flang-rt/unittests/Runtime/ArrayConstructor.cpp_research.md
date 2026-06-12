# Research: sources/llvm-project/flang-rt/unittests/Runtime/ArrayConstructor.cpp

## Purpose
Tests runtime support for building temporary arrays for Fortran array constructors, including scalar elements, array-valued elements, character length handling, and runtime error checks.

## Important APIs/data structures
Uses `ArrayConstructorVector`, `Descriptor`, `StaticDescriptor`, `MakeArray`, `RTNAME(InitArrayConstructorVector)`, `RTNAME(PushArrayConstructorSimpleScalar)`, and `RTNAME(PushArrayConstructorValue)`.

## Control flow
The basic test initializes an allocatable result with unknown then known extent, repeatedly pushes a scalar and two arrays, and validates element ordering and allocation size. The character test repeats scalar and array character operands while deriving length parameters. The death test pushes mismatched character lengths and expects a runtime crash message.

## Dependencies
Depends on local `tools.h`, GoogleTest, runtime array-constructor and descriptor internals, public allocatable API, and C++ memory utilities.

## Integration points
Included in `RuntimeTests`; covers runtime calls emitted for lowered array constructors, especially when compile-time extent or character length is unavailable.

## Risks
Reallocation policy and `actualAllocationSize` expectations are implementation-sensitive. Character length inference must remain consistent with Fortran 2018 constraints.

## Test/build signals
Uses normal gtest assertions and `ASSERT_DEATH`; death-message matching depends on `CrashHandlerFixture` behavior in the containing test binary.

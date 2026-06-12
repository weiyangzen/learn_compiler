# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/wrapper_function_utils_test.cpp

## Purpose
This unit test validates high-level wrapper-function utilities used to serialize calls, dispatch them, handle methods, and deserialize results.

## Important APIs/Data Structures
It tests `WrapperFunctionResult`, `WrapperFunction`, `WrapperFunctionCall`, `JITDispatch`, `ExecutorAddr`, `ExecutorAddrRange`, SPS signatures, and `makeMethodWrapperHandler`.

## Control Flow
Tests check default and copied wrapper results, range/string/out-of-band-error construction, empty call creation, void and integer wrapper dispatch through a local `__orc_rt_jit_dispatch`, method calls on an object address, serialized wrapper calls, void result handling, and typed result deserialization.

## Dependencies
The file includes `common.h`, `jit_dispatch.h`, `wrapper_function_utils.h`, and GoogleTest. It provides local definitions of `__orc_rt_jit_dispatch_ctx` and `__orc_rt_jit_dispatch` for the test environment.

## Integration Points
These utilities are the bridge between C-compatible ORC runtime dispatch and C++ typed handlers. They depend on SPS layout and executor address conversions.

## Risks
The test dispatch is local and synchronous, so it does not cover remote executor failures, malformed argument blobs beyond utility error paths, allocation failures, or ABI differences across processes.

## Test/Build Signals
Passing tests show that wrapper results own memory correctly, calls serialize and dispatch, method wrappers recover objects from executor addresses, and return values deserialize. Failures can break JIT dispatch plumbing.

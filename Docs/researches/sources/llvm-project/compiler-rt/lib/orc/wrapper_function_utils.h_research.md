# Research: sources/llvm-project/compiler-rt/lib/orc/wrapper_function_utils.h

## Purpose
This header provides C++ utilities for ORC wrapper functions: owning result buffers, typed call/handle helpers, method wrapper adapters, and serializable wrapper-call objects.

## Important APIs/Data Structures
Key types include `WrapperFunctionResult`, `WrapperFunction<SPSRet(SPSArgs...)>`, `MethodWrapperHandler`, `WrapperFunctionCall`, and `SPSWrapperFunctionCall`. Internal helpers serialize and deserialize normal returns, `Error`, and `Expected<T>`.

## Control Flow
Callers serialize arguments into a `WrapperFunctionResult`, dispatch a C-style wrapper function, check out-of-band errors, and deserialize the return value. Handlers deserialize arguments, invoke the target callable, and serialize the result. `WrapperFunctionCall::run` casts an `ExecutorAddr` to a wrapper function pointer and invokes it.

## Dependencies
The header includes `error.h`, `executor_address.h`, `orc_rt/c_api.h`, `simple_packed_serialization.h`, and `<type_traits>`. It also uses standard tuples, vectors, strings, and move semantics made available through included headers.

## Integration Points
This is central to ORC JIT dispatch. It links C ABI result buffers with typed C++ handlers and SPS encodings for arguments, errors, expected values, and executor address ranges.

## Risks
ABI correctness depends on matching SPS signatures and function pointer casts. Out-of-band errors short-circuit normal deserialization. Empty or invalid `ExecutorAddr` calls are unsafe if executed. Memory ownership relies on correct C API dispose behavior.

## Test/Build Signals
`wrapper_function_utils_test.cpp` validates result ownership, local dispatch, method calls, serialized calls, void returns, and integer returns. Failures indicate serialization, dispatch, ownership, or error-path regressions.

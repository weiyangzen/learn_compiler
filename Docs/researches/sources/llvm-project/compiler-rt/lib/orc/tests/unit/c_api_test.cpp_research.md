# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/c_api_test.cpp

## Purpose

`c_api_test.cpp` tests the C ABI wrapper-result storage used by ORC runtime wrapper functions. It verifies initialization, inline versus heap allocation, construction from ranges and strings, disposal, and out-of-band error handling.

## Important APIs and Data Structures

The tested C APIs are `orc_rt_WrapperFunctionResultInit`, `orc_rt_WrapperFunctionResultAllocate`, `orc_rt_WrapperFunctionResultData`, `orc_rt_WrapperFunctionResultSize`, `orc_rt_WrapperFunctionResultEmpty`, `orc_rt_WrapperFunctionResultGetOutOfBandError`, `orc_rt_CreateWrapperFunctionResultFromRange`, `orc_rt_CreateWrapperFunctionResultFromString`, `orc_rt_CreateWrapperFunctionResultFromOutOfBandError`, and `orc_rt_DisposeWrapperFunctionResult`.

## Control Flow

Tests allocate small payloads that fit inline and large payloads that use heap storage, write deterministic byte patterns, check size/data accessors, confirm ordinary payloads are not out-of-band errors, and dispose results. Range and string constructors are checked for both storage modes. The out-of-band error test verifies copied error text and, in non-`NDEBUG` builds, death checks for invalid data/size access.

## Dependencies

The file depends on `orc_rt/c_api.h`, gtest, C string comparison for the error test, and the C API implementation linked through the ORC runtime test library.

## Integration Points

Every exported wrapper function returns `orc_rt_WrapperFunctionResult`, so these tests cover the memory and error channel used by platform wrappers, dispatch callbacks, and generic run/dlfcn wrappers.

## Risks

The tests assume the inline threshold is `sizeof(const char *)`. They focus on local construction/disposal and do not test cross-process transport or malformed result structs. Death checks run only when assertions are enabled.

## Test and Build Signals

Build/test signals are successful C API linkage and passing gtest cases for small, large, range, string, and out-of-band error result paths.

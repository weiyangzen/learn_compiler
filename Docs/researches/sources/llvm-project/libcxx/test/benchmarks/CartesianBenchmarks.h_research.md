# Research: sources/llvm-project/libcxx/test/benchmarks/CartesianBenchmarks.h

## Purpose
Provides template utilities for registering Google Benchmark cases over compile-time and runtime Cartesian products.

## Important APIs/Data Structures
Important APIs are `EnumValuesAsTuple`, `makeCartesianProductBenchmark`, and `maybeOpaque`. Internal helpers create enum value wrappers, expand tuple dimensions, detect optional `skip()`, and register benchmark lambdas.

## Control Flow
Runtime argument ranges are expanded into every tuple combination. Compile-time tuple dimensions instantiate benchmark template classes. Each benchmark object is constructed, optionally skipped, and otherwise registered under its `name()` with a lambda that calls `run`.

## Dependencies
Uses `<string>`, `<tuple>`, `<type_traits>`, `<vector>`, Google Benchmark, and `test_macros.h`.

## Integration Points
Included by libc++ benchmark helpers to reduce repeated registration boilerplate for type/order/size dimensions.

## Risks
Template expansion can produce many benchmarks and long compile times. Names must be unique, and `skip()` detection must not instantiate invalid combinations.

## Test/Build Signals
Signals include successful benchmark compilation and expected registered benchmark names for users of Cartesian dimensions.

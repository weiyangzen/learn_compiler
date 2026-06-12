# Research: sources/llvm-project/lldb/test/API/functionalities/return-value/call-func.cpp

## Purpose
Defines a large matrix of functions and data types used by LLDB return-value tests to validate ABI-specific return materialization.

## Important APIs and Data Structures
Declared includes are none. Important functions are `inner_sint`, `outer_sint`, `inner_float`, `outer_float`, `return_double`, `return_long_double`, `return_pointer`, `return_one_int`, `return_two_int`, `return_three_int`, `return_four_int`, `return_five_int`. Important structs/classes are `one_int`, `two_int`, `three_int`, `four_int`, `five_int`, `one_int_one_double`, `one_int_one_double_one_int`, `one_short_one_double_one_short`, `three_short_one_float`, `one_int_one_float_one_int`, `one_float_one_int_one_float`, `one_double_two_float`. Globals include `outer_value`, `one_field`, `first_field`, `second_field`, `third_field`, `fourth_field`, `fifth_field`, `b1`, `b2`, `b3`, `ns`, `bfs`. Fixture markers include no explicit test markers.

## Control Flow
Control flows through scalar and aggregate return functions called from `main`; the paired Python test stops in selected callees, steps out, and compares `GetStopReturnValue` against the function bodies' expected values.

## Dependencies
Dependencies are limited to the source-level includes, compiler support for the language features used, and LLDB test macros such as `LLDB_TEST_API` or `LLDB_DYLIB_EXPORT` where present.

## Integration Points
The file is compiled by the sibling Makefile and consumed by the paired Python API test as the inferior executable, shared library, or saved-core generator.

## Risks
Risks include optimizing away expected frames or locals, platform ABI differences, missing debug info, source-marker text drift, and deliberate crashes changing before LLDB can capture the intended state.

## Test and Build Signals
Signals are successful fixture compilation, expected breakpoint or crash stop, and paired API assertions that inspect frames, variables, exported symbols, or diagnostics.

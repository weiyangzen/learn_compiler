# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.badcall/visibility_inlines_hidden.cpp

## Purpose
Tests `std::function` and `std::bad_function_call` linkage behavior when compiling user code with `-fvisibility-inlines-hidden`.

## Important APIs/Data Structures
Important APIs are `std::function<void()>`, `std::function<int()>`, `std::bad_function_call`, and exception handling around empty function invocation.

## Control Flow
`test_call` stores and invokes `foo` through `std::function`. `test_throw` invokes an empty `std::function<int()>`, expects `std::bad_function_call` when exceptions are enabled, and asserts failure otherwise. `main` runs both.

## Dependencies
Direct includes are `<functional>`, `"test_macros.h"`, `"assert.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This is an ABI/linker integration test ensuring weak hidden user symbols do not override the strong library definition of `bad_function_call`, especially for XCOFF behavior noted in the source.

## Risks
Visibility or symbol-resolution regressions can turn a correct template instantiation into link/runtime failures or mismatched exception types.

## Test/Build Signals
Lit/build annotations: `ADDITIONAL_COMPILE_FLAGS: -fvisibility-inlines-hidden`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.

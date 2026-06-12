# Research: sources/llvm-project/libcxxabi/test/catch_function_01.pass.cpp

## Purpose

This test verifies function throw expressions and handler matching. Throwing a function name yields a function pointer exception object, which must not be caught by function reference or `void*` handlers.

## Important APIs and Data Structures

The file defines `typedef void Function();`, a function `f`, and overload-like `can_convert` templates used to check compile-time convertibility. Handlers cover `Function&`, `void*`, `Function*`, and `...`.

## Control Flow

`main` asserts that `&f` cannot convert to `Function&` or `void*`. It then throws `f`, expecting decay to `void (*)()`. The `Function&` and `void*` handlers must fail, while `catch (Function*)` must succeed.

## Dependencies

The test depends on exceptions, function-to-pointer conversion in throw expressions, and function pointer type matching. It is `XFAIL: gcc` for a known GCC issue allowing function pointer catches by reference.

## Integration Points

It exercises libcxxabi type matching for function pointer exceptions and ensures regular object pointer conversions to `void*` are not applied to function pointers.

## Risks

Conflating function types, function references, and function pointers can produce invalid matches. A too-permissive pointer conversion path could catch a function pointer as `void*`.

## Test and Build Signals

The test is unsupported without exceptions and expected to fail on GCC. Passing requires `catch (Function*)` to be the only matching handler.

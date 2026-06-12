# Research: sources/llvm-project/libcxxabi/test/catch_function_02.pass.cpp

## Purpose

This test verifies the positive adjusted handler case for function types. A catch declaration written as a function type by value is equivalent to a function pointer handler and should catch a thrown function.

## Important APIs and Data Structures

The file defines `void f()` and `typedef void Function();`. The important handler is `catch (Function b)`, which is adjusted by the language rules to a function pointer handler.

## Control Flow

`main` throws `f`, which converts to a function pointer exception object. The adjusted `catch (Function b)` handler should catch it. The catch-all asserts false if the function-typed handler did not match.

## Dependencies

The test requires exception support and correct function type adjustment in catch declarations. It uses only `<cassert>` beyond runtime exception support.

## Integration Points

It complements `catch_function_01.pass.cpp`, distinguishing invalid function reference catches from valid adjusted function value catches in libcxxabi handler matching.

## Risks

If handler type adjustment is not reflected in emitted typeinfo or runtime comparison, this valid handler could be rejected. Overcorrecting could incorrectly allow reference handlers.

## Test and Build Signals

Lit marks it unsupported under `no-exceptions`. Success is reaching `catch (Function b)` and returning zero without the catch-all firing.

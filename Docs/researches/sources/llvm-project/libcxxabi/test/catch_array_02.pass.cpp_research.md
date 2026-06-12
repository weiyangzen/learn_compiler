# Research: sources/llvm-project/libcxxabi/test/catch_array_02.pass.cpp

## Purpose

This test verifies the positive array handler case: an array catch declaration by value is adjusted to a pointer type and can catch an exception produced by throwing an array expression.

## Important APIs and Data Structures

The source defines `typedef char Array[4]`, initializes a local `Array`, and uses `catch (Array b)`. In a catch declaration, this by-value array form is equivalent to a pointer handler.

## Control Flow

`main` throws the local array. The throw expression decays to `char*`; `catch (Array b)` should match because the handler declaration is adjusted to `char*`. The following catch-all asserts false if the adjusted handler did not catch.

## Dependencies

The test requires exception support and standard catch-declaration adjustment semantics for array by-value parameters. It uses only `<cassert>` and the libcxxabi exception matching runtime.

## Integration Points

It pairs with `catch_array_01.pass.cpp` to distinguish array reference handlers from adjusted array value handlers. Together they constrain libcxxabi's handler type matching for array-related type encodings.

## Risks

A runtime that compares the source spelling of the handler too literally could reject this valid catch. Conversely, overgeneralizing this behavior to references would break the companion test.

## Test and Build Signals

Lit marks the file unsupported when exceptions are disabled. The success signal is that `catch (Array b)` handles the thrown pointer and no assertion fires.

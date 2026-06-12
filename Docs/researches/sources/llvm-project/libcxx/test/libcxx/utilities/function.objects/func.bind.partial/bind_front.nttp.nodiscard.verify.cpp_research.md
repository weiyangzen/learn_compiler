# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.bind.partial/bind_front.nttp.nodiscard.verify.cpp

## Purpose

This verify test checks libc++'s extension that `std::bind_front<NTTP>` is marked `[[nodiscard]]`. It intentionally discards the returned partial-call wrapper.

## Important APIs/Data Structures

The test uses `std::bind_front<test>()`, where `test` is the current function and acts as the NTTP callable. The expected diagnostic is a warning for ignoring a nodiscard return value.

## Control Flow

The only executable-looking statement is inside `void test()`, but the file is a compile-time diagnostic test. The ignored `std::bind_front` result must trigger the annotated warning.

## Dependencies

The file includes `<functional>` and requires C++26 or later via `REQUIRES: std-at-least-c++26`.

## Integration Points

It validates the public C++26 `std::bind_front<NTTP>` overload and libc++'s attribute policy for partial-application factories. It complements behavioral compile tests by checking diagnostics.

## Risks

Warning wording and attribute propagation are compiler-sensitive. If the factory delegates through helper layers, the nodiscard annotation must remain visible on the public overload.

## Test/Build Signals

A passing verify run emits exactly the expected ignored-nodiscard warning for the `std::bind_front<test>()` call and no unexpected diagnostics.

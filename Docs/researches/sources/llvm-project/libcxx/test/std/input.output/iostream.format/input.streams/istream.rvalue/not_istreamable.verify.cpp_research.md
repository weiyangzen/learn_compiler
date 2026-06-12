# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.rvalue/not_istreamable.verify.cpp

## Purpose

This negative compile test verifies that rvalue `istream` extraction is not made viable for a type that has no valid extractor.

## Important APIs and Data Structures

It defines an empty `Foo` and forms two unevaluated `decltype` expressions using `std::declval<std::istream>() >> Foo&` and `std::declval<std::istream>() >> Foo`. The important API is the constrained rvalue stream extraction template.

## Control Flow

Compilation is expected to diagnose invalid operands for both expressions. There is no runtime control flow because this is a `.verify.cpp` test consumed by the libc++ compile-fail harness.

## Dependencies

It depends on `<istream>` and `<utility>` for `std::declval`.

## Integration Points

The test integrates with `[istream.rvalue]` by ensuring the forwarding extractor does not accidentally accept arbitrary non-istreamable types.

## Risks

The risk is over-permissive SFINAE or concepts on the rvalue extractor, which could turn invalid user code into hard-to-understand instantiations or accept operations with no meaningful extraction semantics.

## Test/Build Signals

The build signal is the expected-error annotations matching compiler diagnostics. The test should fail if the code compiles or if diagnostics no longer match the verify expectations.

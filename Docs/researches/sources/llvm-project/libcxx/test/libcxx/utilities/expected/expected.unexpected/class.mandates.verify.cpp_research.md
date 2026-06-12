# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.unexpected/class.mandates.verify.cpp

## Purpose
This negative compile test validates class-template mandates for `std::unexpected<E>`. It ensures `E` cannot be an array type, cv-qualified type, reference type, or another `std::unexpected` specialization.

## Important APIs/data structures
The only public API under test is `std::unexpected<E>`. Explicit template instantiations with `int[2]`, `const int`, `int&`, `std::unexpected<int>`, and `volatile int` provide invalid examples.

## Control flow
There is no runtime logic. Each explicit instantiation is expected to trigger a compile-time static assertion referencing `[expected.un.general]`.

## Dependencies
It includes `<expected>` and uses the Clang verify harness. The file is unsupported before C++23.

## Integration points
The test ties `std::unexpected`'s class-level constraints to the same validity rules used by `std::expected` error-type transformations. It is a baseline for tests that rely on invalid `unexpected` arguments.

## Risks
Because it explicitly instantiates invalid templates, changes in where the assertion fires can affect diagnostic locations. The intended semantic risk is accidentally accepting forbidden error object categories.

## Test/build signals
Passing signal is verify-mode compilation with one expected static assertion per invalid instantiation. Missing diagnostics indicate relaxed `std::unexpected` constraints.

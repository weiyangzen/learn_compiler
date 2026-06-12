# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.unexpected/swap.mandates.verify.cpp

## Purpose
This negative compile test checks the mandate on `std::unexpected<E>::swap`. It ensures `swap` is only usable when `E` is swappable.

## Important APIs/data structures
The file uses `std::unexpected<Foo>::swap` and a local `Foo` whose unqualified `swap(Foo&, Foo&)` is deleted. That deleted overload makes `std::is_swappable_v<Foo>` false.

## Control flow
The `test()` function constructs a `std::unexpected<Foo>` and calls `f1.swap(f1)`. Verify comments expect the member function instantiation note and libc++ static assertion.

## Dependencies
It includes `<expected>`. The test requires C++23 and uses `-Xclang -verify-ignore-unexpected=error` for diagnostic filtering.

## Integration points
The file validates a public modifier on `std::unexpected` and its dependency on standard swappability traits. It indirectly protects `expected` code paths that swap unexpected states.

## Risks
ADL and trait behavior are central here; changing the fixture or the implementation's swap lookup can alter the result. Diagnostic wording changes in the static assertion also affect the verify expectations.

## Test/build signals
Passing signal is verify-mode compilation with the expected assertion that `unexpected::swap` requires `is_swappable_v<E>`. Successful compilation without errors would indicate a mandate regression.

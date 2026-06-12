# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/Matcher.h

## Purpose
`Matcher.h` provides CRTP boilerplate for concise variant-style pattern matching in FIR support code.

## Important APIs/data structures
`fir::details::matches` combines call operators from multiple lambdas. `fir::details::matcher<N>` provides `match` overloads that call `Fortran::common::visit` on `static_cast<N *>(this)->matchee()`.

## Control flow
A derived class supplies `matchee()`. Calling `match` forwards visitor lambdas into `Fortran::common::visit`, dispatching based on the active alternative of the matchee.

## Dependencies
The header depends on `flang/Common/idioms.h` and `<variant>`.

## Integration points
This is a local convenience layer for code that represents choices with variants and wants compact visitor syntax.

## Risks
The CRTP pattern requires derived classes to implement compatible `matchee()` methods. Visitor overload ambiguity or missing variant alternatives will surface as template diagnostics.

## Test/build signals
Compile-time use in a derived matcher is the main signal. Focused tests can instantiate const and non-const matchers and verify correct visitor dispatch.

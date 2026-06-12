# Research: sources/llvm-project/flang/include/flang/Evaluate/formatting.h

## Purpose
This header provides generic `llvm::raw_ostream` insertion operators for Evaluate representation classes. It avoids needing direct friend operators on many template instantiations by routing output through `AsFortran` methods.

## Important APIs/data structures
The overload set supports objects with `AsFortran(llvm::raw_ostream&)`, objects with string-returning `AsFortran()`, `common::Indirection<A, COPYABLE>`, and `std::optional<A>`. Optional values print their contained value or `(nullopt)`.

## Control flow
All behavior is template SFINAE: overload viability is determined from the expression in the trailing return type. Indirection formatting forwards to `.value()`. Optional formatting branches on presence.

## Dependencies
The header depends on `flang/Common/indirection.h`, `llvm/Support/raw_ostream.h`, `<optional>`, and `<type_traits>`.

## Integration points
Most expression, constant, real, complex, and static-data types expose `AsFortran` and rely on these operators for diagnostics, dumps, and source-like rendering.

## Risks
Overload ambiguity can appear if a type exposes both stream and string `AsFortran` forms with compatible signatures. This is an internal convenience header and comments state it is meant for representation-defining headers, not broad external inclusion.

## Test/build signals
Build failures are the primary signal for formatting contract drift. Tests should include object, indirection, and null/non-null optional formatting for representative expression and constant types.

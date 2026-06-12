# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/Inputs/foo2.h

## Purpose
Provides a second header declaring `foo()` so tests can model multiple providers for one symbol.

## Important APIs/data structures
Defines include guard `FOO2_H` and declaration `int foo();`.

## Control flow
No runtime control flow; it is a header fixture.

## Dependencies
Has no dependencies.

## Integration points
Used by `multiple-providers.cpp` alongside `foo.h` to ensure include-cleaner does not remove either provider when both can satisfy a symbol.

## Risks
If this diverges from `foo.h`, the multiple-provider scenario stops testing duplicate providers.

## Test/build signals
`multiple-providers.cpp` checks that neither `"foo.h"` nor `"foo2.h"` is reported for removal.

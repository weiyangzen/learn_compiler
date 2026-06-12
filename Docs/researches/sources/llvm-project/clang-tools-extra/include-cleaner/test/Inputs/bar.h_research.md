# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/Inputs/bar.h

## Purpose
Provides a simple test header declaring `bar()` for include-cleaner regression tests.

## Important APIs/data structures
Defines include guard `BAR_H` and declaration `int bar();`.

## Control flow
No runtime control flow; it is a header fixture.

## Dependencies
Has no dependencies.

## Integration points
Included by `foobar.h` and used to demonstrate unused transitive providers in CLI tests.

## Risks
Changing the declaration or guard can alter which includes appear used in fixture tests.

## Test/build signals
Lit tests using `foobar.h` validate that this header remains a distinct unused provider when `bar()` is not referenced.

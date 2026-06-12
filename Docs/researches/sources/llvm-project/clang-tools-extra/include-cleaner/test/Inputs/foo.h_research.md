# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/Inputs/foo.h

## Purpose
Provides a simple test header declaring `foo()` for include-cleaner regression tests.

## Important APIs/data structures
Defines include guard `FOO_H` and declaration `int foo();`.

## Control flow
No runtime control flow; it is a header fixture.

## Dependencies
Has no dependencies.

## Integration points
Used by `tool.cpp`, `html.cpp`, `multiple-providers.cpp`, and `foobar.h` to test missing/used include behavior.

## Risks
Changing the declaration name would invalidate tests that reference `foo()`.

## Test/build signals
CLI tests expecting insertion or preservation of `"foo.h"` validate this file.

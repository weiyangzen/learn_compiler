# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/include-cleaner/all2.h

## Purpose

Provides a second aggregate include-cleaner fixture equivalent to `all1.h`.

## Important APIs and Data Structures

Its API surface is the pair of includes for `bar.h` and `foo.h`.

## Control Flow

Tests can use it to distinguish multiple headers that provide the same symbols or include graph shape.

## Dependencies

Depends on sibling include-cleaner fixture headers.

## Integration Points

Integrated by include-cleaner tests around provider selection and duplicate include paths.

## Risks

Equivalence with `all1.h` is intentional; accidental divergence changes test meaning.

## Test and Build Signals

Signals are include-cleaner tests that compare or choose among duplicate aggregate providers.

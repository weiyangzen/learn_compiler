# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/include-cleaner/foo.h

## Purpose

Provides a minimal class declaration fixture for include-cleaner tests.

## Important APIs and Data Structures

Declares `class Foo {};` as the symbol supplied by this header.

## Control Flow

Tests reference `Foo` through direct or aggregate includes to validate include-cleaner behavior.

## Dependencies

Depends only on basic C++ class syntax.

## Integration Points

Integrated into the include-cleaner fixture graph through `all1.h` and `all2.h`.

## Risks

Changing the class name or provider header relationship changes include-cleaner expected results.

## Test and Build Signals

Signals are include-cleaner tests mapping `Foo` uses to the correct header.

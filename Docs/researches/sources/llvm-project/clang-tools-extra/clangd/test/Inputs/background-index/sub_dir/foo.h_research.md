# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/background-index/sub_dir/foo.h

## Purpose

Provides the header declaration paired with the background-index source fixture.

## Important APIs and Data Structures

Declares `int foo();` under simple include guards or plain header structure.

## Control Flow

The source includes this header, allowing tests to verify header/source relationship indexing.

## Dependencies

Depends only on basic C++ declaration syntax.

## Integration Points

Integrated by background-index tests and compile flag discovery under `sub_dir`.

## Risks

Changing the declaration name or signature changes expected symbol matching with `foo.cpp`.

## Test and Build Signals

Signals are background-index tests resolving the include and merging declaration/definition data.

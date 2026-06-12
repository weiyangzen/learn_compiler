# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/BenchmarkSource.cpp

## Purpose

Provides a minimal benchmark source fixture that includes `BenchmarkHeader.h`.

## Important APIs and Data Structures

The only API surface is the include directive that pulls in the benchmark declarations.

## Control Flow

Compilation/parsing flows through the header so tests can exercise include handling and symbol extraction from a source file.

## Dependencies

Depends on the sibling benchmark header and normal include path setup in tests.

## Integration Points

Integrated by clangd benchmark or indexing tests requiring a source/header pair.

## Risks

If include paths change, this one-line source may stop resolving the header and invalidate benchmark setup.

## Test and Build Signals

Signals are successful parsing/indexing of the benchmark source fixture.

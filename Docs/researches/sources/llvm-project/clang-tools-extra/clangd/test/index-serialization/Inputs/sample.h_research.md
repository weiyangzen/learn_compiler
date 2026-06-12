# Research: sources/llvm-project/clang-tools-extra/clangd/test/index-serialization/Inputs/sample.h

## Purpose

Provides the header side of the index serialization sample.

## Important APIs and Data Structures

Declares `struct Foo` and its virtual member used by `sample.cpp`.

## Control Flow

The source includes this header so index serialization tests can capture declarations, definitions, inheritance, and overrides.

## Dependencies

Depends only on basic C++ struct and virtual function syntax.

## Integration Points

Integrated with `sample.cpp` in index serialization fixture setup.

## Risks

Any signature change alters generated symbol IDs, refs, and override relationships.

## Test and Build Signals

Signals are index serialization tests loading stable header symbols and source references.

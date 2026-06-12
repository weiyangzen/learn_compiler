# Research: sources/llvm-project/clang-tools-extra/clangd/test/index-serialization/Inputs/sample.cpp

## Purpose

Provides a sample source file for index serialization tests.

## Important APIs and Data Structures

Includes `sample.h`, defines `Bar : public Foo`, and overrides `Func()`.

## Control Flow

Tests compile/index the source with its header, serialize the resulting index shard, and compare symbol/ref data.

## Dependencies

Depends on sibling `sample.h` and ordinary C++ inheritance/override syntax.

## Integration Points

Integrated into index serialization test inputs as the source half of a header/source pair.

## Risks

Changing class names, inheritance, or overrides changes symbol IDs and serialized expectations.

## Test and Build Signals

Signals are serialization tests producing stable symbols and references for `Foo`, `Bar`, and `Func`.

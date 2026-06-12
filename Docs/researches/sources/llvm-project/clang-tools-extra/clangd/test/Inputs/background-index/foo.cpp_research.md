# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/background-index/foo.cpp

## Purpose

Provides a tiny source fixture for background-index tests.

## Important APIs and Data Structures

Contains an include of `sub_dir/foo.h` and a definition `int foo() { return 42; }`.

## Control Flow

Background-index tests compile this file, resolve the header, and index the function declaration/definition pair.

## Dependencies

Depends on the sibling header and test compile command discovery.

## Integration Points

Integrated into tests for background indexing and compile flag lookup from subdirectories.

## Risks

The fixture is intentionally small; any symbol or include change affects golden index expectations.

## Test and Build Signals

Signals are background-index tests finding both declaration and definition of `foo`.

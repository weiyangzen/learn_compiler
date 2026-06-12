# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/include-cleaner/bar.h

## Purpose

Provides a minimal class declaration fixture for include-cleaner tests.

## Important APIs and Data Structures

Declares `class Bar {};` as the symbol supplied by this header.

## Control Flow

Tests include aggregate or direct headers and reference `Bar` to check include-cleaner attribution.

## Dependencies

Depends only on basic C++ class syntax.

## Integration Points

Integrated into the include-cleaner fixture graph through `all1.h` and `all2.h`.

## Risks

Changing the class name or shape breaks expected symbol-provider mappings.

## Test and Build Signals

Signals are include-cleaner diagnostics or absence of diagnostics for `Bar` references.

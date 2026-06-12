# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/include-cleaner/all1.h

## Purpose

Provides an include-cleaner fixture header that includes both `bar.h` and `foo.h`.

## Important APIs and Data Structures

The important contents are the two include directives used to model aggregate header behavior.

## Control Flow

Include-cleaner tests include this file and observe whether transitive or direct include usage is diagnosed correctly.

## Dependencies

Depends on sibling `bar.h` and `foo.h` fixtures.

## Integration Points

Integrated into include-cleaner tests comparing alternate aggregate headers.

## Risks

Small include order or path changes can affect expected diagnostics and include graph edges.

## Test and Build Signals

Signals are include-cleaner tests recognizing both provided classes through this aggregate header.

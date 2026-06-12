# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/utils/RootDirectory.py

## Purpose
shared Dexter utility module. Module documentation begins: Utility functions related to DExTer's directory layout..

## Important APIs/Data Structures
- function get_root_directory() at line 12.

## Control Flow
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: abspath, join, basename, dirname.

## Dependencies
- imports os

## Integration Points
- Consumed by adjacent Dexter modules through normal Python imports within the listed subset.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.

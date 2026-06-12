# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/utils/Environment.py

## Purpose
shared Dexter utility module. Module documentation begins: Utility functions for querying the current environment..

## Important APIs/Data Structures
- function is_native_windows() at line 12.
- function has_pywin32() at line 16.

## Control Flow
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.

## Dependencies
- imports os
- imports win32com.client
- imports win32api

## Integration Points
- Consumed by adjacent Dexter modules through normal Python imports within the listed subset.

## Risks
- Windows/Visual Studio COM automation is platform- and installation-sensitive.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.

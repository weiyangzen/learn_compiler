# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/utils/Timer.py

## Purpose
shared Dexter utility module. Module documentation begins: RAII-style timer class to be used with a 'with' statement to get wall clock.

## Important APIs/Data Structures
- class Timer extends object at line 19; key methods: __init__, __enter__, __exit__, elapsed, now.
- function _indent(indent) at line 15.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: time, fn, _indent, format.

## Dependencies
- imports sys
- imports time

## Integration Points
- Consumed by adjacent Dexter modules through normal Python imports within the listed subset.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.

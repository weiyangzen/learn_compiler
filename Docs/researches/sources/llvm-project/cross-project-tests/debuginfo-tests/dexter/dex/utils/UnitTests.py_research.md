# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/utils/UnitTests.py

## Purpose
shared Dexter utility module. Module documentation begins: Unit test harness..

## Important APIs/Data Structures
- class DexTestLoader extends TestLoader at line 20; key methods: _match_path.
- class TestUnitTests extends TestCase at line 60; key methods: test_sanity.
- function unit_tests_ok(context) at line 39.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: basename, is_native_windows, fnmatch, Timer, discover, StringIO, run, wasSuccessful, assertEqual, dirname.

## Dependencies
- imports fnmatch (fnmatch)
- imports os
- imports unittest
- imports io (StringIO)
- imports dex.utils (is_native_windows, has_pywin32)
- imports dex.utils (PreserveAutoColors, PrettyOutput)
- imports dex.utils (Timer)

## Integration Points
- Connects to Dexter package modules: dex.utils.

## Risks
- Windows/Visual Studio COM automation is platform- and installation-sensitive.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
- Contains or supports Python unittest execution paths.

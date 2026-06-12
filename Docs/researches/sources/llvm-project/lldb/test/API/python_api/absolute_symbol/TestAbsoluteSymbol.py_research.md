# Research: sources/llvm-project/lldb/test/API/python_api/absolute_symbol/TestAbsoluteSymbol.py

## Purpose

Test absolute symbols in ELF files to make sure they don't create sections and

## Important APIs and Data Structures

Important test structures include classes `TestAbsoluteSymbol`; functions `test_absolute_symbol`; and SB/API calls `CreateTarget`, `FindSymbol`, `GetEndAddress`, `GetName`, `GetSize`, `GetStartAddress`, `GetValue`, `SBAddress`, `SBSymbol`.

## Control Flow

The LLDB test harness instantiates the `TestBase` subclass, optionally builds local fixtures, creates targets or debugger objects, drives breakpoints or commands, and asserts SB API results. Test entry points include `test_absolute_symbol`.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test. Decorator gates include `no_debug_info_test`.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

The main risks are API contract drift, platform-specific skips getting out of sync, fragile source-marker strings, and tests accidentally depending on stale process/debugger state.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions. The test is explicitly structured to run without normal debug info where marked.

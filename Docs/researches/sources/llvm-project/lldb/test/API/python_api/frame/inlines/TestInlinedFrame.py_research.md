# Research: sources/llvm-project/lldb/test/API/python_api/frame/inlines/TestInlinedFrame.py

## Purpose

Testlldb Python SBFrame APIs IsInlined() and GetFunctionName().

## Important APIs and Data Structures

Important test structures include classes `InlinedFrameAPITestCase`; functions `setUp`, `test_stop_at_outer_inline`; and SB/API calls `BreakpointCreateByName`, `CreateTarget`, `GetFileSpec`, `GetFilename`, `GetFrameAtIndex`, `GetFunctionName`, `GetLineEntry`, `GetNumLocations`, `GetProcess`, `GetState`, `LaunchSimple`, `SBFrame`.

## Control Flow

The LLDB test harness instantiates the `TestBase` subclass, optionally builds local fixtures, creates targets or debugger objects, drives breakpoints or commands, and asserts SB API results. Test entry points include `test_stop_at_outer_inline`.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

The main risks are API contract drift, platform-specific skips getting out of sync, fragile source-marker strings, and tests accidentally depending on stale process/debugger state.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions.

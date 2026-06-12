# Research: sources/llvm-project/lldb/test/API/python_api/debugger/TestDebuggerAPI.py

## Purpose

Test Debugger APIs.

## Important APIs and Data Structures

Important test structures include classes `DebuggerAPITestCase`; functions `test_debugger_api_boundary_condition`, `test_debugger_delete_invalid_target`, `test_debugger_internal_variables`, `test_CreateTarget_platform`, `test_CreateTarget_arch`, `test_SetDestroyCallback`, `test_AddDestroyCallback`, `test_RemoveDestroyCallback`, `test_RemoveDestroyCallback_invalid_token`, `test_HandleDestroyCallback`, `test_version`, `test_find_target_with_unique_id`, and 14 more; and SB/API calls `CreateTarget`, `FindTargetByGloballyUniqueID`, `FindTargetWithFileAndArch`, `GetGloballyUniqueID`, `GetID`, `GetIndexOfTarget`, `GetInstanceName`, `GetInternalVariableValue`, `GetName`, `GetPlatform`, `GetScriptingLanguage`, `GetSize`, `GetStringAtIndex`, `GetVersionString`, `GetWorkingDirectory`, `HandleCommand`, and 17 more.

## Control Flow

The LLDB test harness instantiates the `TestBase` subclass, optionally builds local fixtures, creates targets or debugger objects, drives breakpoints or commands, and asserts SB API results. Test entry points include `test_debugger_api_boundary_condition`, `test_debugger_delete_invalid_target`, `test_debugger_internal_variables`, `test_CreateTarget_platform`, `test_CreateTarget_arch`, `test_SetDestroyCallback`, `test_AddDestroyCallback`, `test_RemoveDestroyCallback`, `test_RemoveDestroyCallback_invalid_token`, `test_HandleDestroyCallback`, and 5 more.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test. Decorator gates include `expectedFailureAll`.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

The main risks are API contract drift, platform-specific skips getting out of sync, fragile source-marker strings, and tests accidentally depending on stale process/debugger state.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions. The test is explicitly structured to run without normal debug info where marked.

# Research: sources/llvm-project/lldb/test/API/python_api/global_module_cache/TestGlobalModuleCache.py

## Purpose

Test the use of the global module cache in lldb

## Important APIs and Data Structures

Important test structures include classes `GlobalModuleCacheTestCase`; functions `check_counter_var`, `copy_to_main`, `test_OneTargetOneDebugger`, `test_TwoTargetsOneDebugger`, `test_OneTargetTwoDebuggers`, `do_test`, `check_image_list_result`, `cleanupDebugger`; and SB/API calls `FindVariable`, `GetCommandInterpreter`, `GetError`, `GetExecutable`, `GetOutput`, `GetValueAsUnsigned`, `HandleCommand`, `SBCommandReturnObject`, `SBDebugger`, `SBError`, `SBFileSpec`, `SetAsync`, `SetSelectedPlatform`.

## Control Flow

The test repeatedly copies alternate C source files into the build source, rebuilds, launches one or more debuggers/targets, and checks that the global module cache does not serve stale module contents.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test. Decorator gates include `expectedFailureAll`, `skipIf(oslist=["linux"], archs=["arm$", "aarch64"])`, `skipIfWindows`.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

The main risks are API contract drift, platform-specific skips getting out of sync, fragile source-marker strings, and tests accidentally depending on stale process/debugger state.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions. The test is explicitly structured to run without normal debug info where marked.

# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/mach-core/TestMachCore.py

## Purpose
This Mach core test converts a YAML core, loads a Python OS plugin, and checks that plugin-created threads are present and that the expected synthetic thread is selected. The file has 61 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Important classes: MachCoreTestCase. Functions/methods: test_selected_thread. Test entry points: test_selected_thread. Imports include lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, showing the harness and API surface used by this file. Decorators/signals include skipIfWindows. LLDB API calls observed include SetAsync, CreateTarget, HandleCommand, LoadCore, GetNumThreads, GetThreadByID, IsValid, GetSelectedThread, GetThreadID. Command strings exercised include settings set target.process.python-os-plugin-path '{}'.

## Control Flow
Control starts in the LLDB test runner, instantiates the `TestBase` subclass or plugin object, prepares targets/processes or synthetic thread data, and then performs assertions through SB API calls and command interpreter output.

## Dependencies
This file depends on LLDB Python API / command interpreter, LLDB test harness (`lldbsuite.test`), LLVM `yaml2obj` fixture conversion, LLDB Python OS plugin protocol, core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/mach-core/operating_system.py`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/mach-core/test.core.yaml`. It integrates through `target.process.python-os-plugin-path` and LLDB's `OperatingSystemPython` plugin callbacks. It integrates through `yaml2obj` conversion before `SBTarget.LoadCore` or module loading.

## Risks
The tests are sensitive to LLDB command output, SB API validity checks, platform decorators, and exact thread/register IDs. Windows path or platform differences are explicitly relevant to this test behavior.

## test/build signals
Runnable test methods: `test_selected_thread`. Uses SB API assertions for structural validation.

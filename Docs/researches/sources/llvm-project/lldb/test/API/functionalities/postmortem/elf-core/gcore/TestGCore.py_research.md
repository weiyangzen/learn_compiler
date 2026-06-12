# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/gcore/TestGCore.py

## Purpose
This test exercises LLDB's `process save-core`/gcore support and validates that the generated ELF core can be reloaded with expected process and stack state. The file has 44 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Important classes: GCoreTestCase. Functions/methods: test_i386, test_x86_64, do_test. Test entry points: test_i386, test_x86_64. Imports include lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, showing the harness and API surface used by this file. Decorators/signals include skipIf(oslist=["windows"]), skipIf(triple="^mips"). LLDB API calls observed include CreateTarget, LoadCore, GetNumThreads, GetProcessID, GetStopReason, GetStopReasonDataAtIndex, DeleteTarget.

## Control Flow
Control starts in the LLDB test runner, instantiates the `TestBase` subclass or plugin object, prepares targets/processes or synthetic thread data, and then performs assertions through SB API calls and command interpreter output.

## Dependencies
This file depends on LLDB Python API / command interpreter, LLDB test harness (`lldbsuite.test`), core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory.

## Risks
The tests are sensitive to LLDB command output, SB API validity checks, platform decorators, and exact thread/register IDs. Windows path or platform differences are explicitly relevant to this test behavior.

## test/build signals
Runnable test methods: `test_i386`, `test_x86_64`. Uses SB API assertions for structural validation.

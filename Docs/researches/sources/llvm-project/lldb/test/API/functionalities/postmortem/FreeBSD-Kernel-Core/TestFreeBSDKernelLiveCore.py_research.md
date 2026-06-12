# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/FreeBSD-Kernel-Core/TestFreeBSDKernelLiveCore.py

## Purpose
This FreeBSD-only API test treats `/dev/mem` as a live kernel core and verifies process metadata plus direct memory reads of the kernel `hz` symbol. The file has 41 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Important classes: FreeBSDKernelLiveCoreTestCase. Functions/methods: test_mem. Test entry points: test_mem. Imports include os, struct, subprocess, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, showing the harness and API surface used by this file. LLDB API calls observed include CreateTarget, LoadCore, GetNumThreads, GetProcessID, GetModuleAtIndex, ReadMemory, DeleteTarget.

## Control Flow
Control starts in the LLDB test runner, instantiates the `TestBase` subclass or plugin object, prepares targets/processes or synthetic thread data, and then performs assertions through SB API calls and command interpreter output.

## Dependencies
This file depends on LLDB Python API / command interpreter, LLDB test harness (`lldbsuite.test`), core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory.

## Risks
The tests are sensitive to LLDB command output, SB API validity checks, platform decorators, and exact thread/register IDs. FreeBSD-specific availability and kernel artifact permissions gate execution.

## test/build signals
Runnable test methods: `test_mem`. Uses `self.expect` command-output assertions. Uses SB API assertions for structural validation.

# Research: sources/llvm-project/lldb/test/API/linux/sepdebugsymlink/TestTargetSymbolsSepDebugSymlink.py

## Purpose
Python LLDB API test driver for separate debug info lookup through symlinks. Source docstring/comment: Testing separate debug info loading for base binary with a symlink..

## Important APIs/Data Structures
File size: 17 lines. classes: TestTargetSymbolsSepDebugSymlink Python functions/tests/helpers: test_target_symbols_sepdebug_symlink_case.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as no_debug_info_test, skipUnlessPlatform(["linux"]), skipIf(hostoslist=["windows"]), skipIfRemote, builds or opens the fixture, drives LLDB through SB APIs and commands, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

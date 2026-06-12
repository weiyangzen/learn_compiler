# Research: sources/llvm-project/lldb/test/API/macosx/extended-backtrace-api/TestExtendedBacktraceAPI.py

## Purpose
Python LLDB API test driver for libdispatch extended backtrace APIs. Source docstring/comment: Test SBThread.GetExtendedBacktraceThread API with queue debugging..

## Important APIs/Data Structures
File size: 130 lines. classes: TestExtendedBacktraceAPI Python functions/tests/helpers: setUp, test_extended_backtrace_thread_api.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessDarwin, add_test_categories(["objc", "pyapi"]), builds or opens the fixture, drives LLDB through SB APIs and commands, including `register fp is not available`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: os, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.lldbplatformutil, lldbsuite.test; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: Makefile. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

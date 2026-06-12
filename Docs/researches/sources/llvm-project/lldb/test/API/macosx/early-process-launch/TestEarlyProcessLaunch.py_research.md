# Research: sources/llvm-project/lldb/test/API/macosx/early-process-launch/TestEarlyProcessLaunch.py

## Purpose
Python LLDB API test driver for early process Objective-C type-system timing. Source docstring/comment: Test that we don't read objc class tables early in process startup..

## Important APIs/Data Structures
File size: 64 lines. classes: TestEarlyProcessLaunch Python functions/tests/helpers: test_early_process_launch.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessDarwin, skipIfAsan, add_test_categories(["pyapi"]), builds or opens the fixture, drives LLDB through SB APIs and commands, including `log disable lldb types`; `log enable -f %s lldb types`; `expression --language objc -- global = 15`; `expression --language objc -- global = 25`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: time, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior; Darwin debugserver remote protocol.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

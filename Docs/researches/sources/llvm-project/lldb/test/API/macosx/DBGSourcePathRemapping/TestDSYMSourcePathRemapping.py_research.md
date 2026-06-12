# Research: sources/llvm-project/lldb/test/API/macosx/DBGSourcePathRemapping/TestDSYMSourcePathRemapping.py

## Purpose
Python LLDB API test driver for dSYM source path remapping. Source docstring/comment: Remove the build sources..

## Important APIs/Data Structures
File size: 63 lines. classes: TestDSYMSourcePathRemapping Python functions/tests/helpers: build, test.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipIf(debug_info=no_match("dsym")), builds or opens the fixture, drives LLDB through SB APIs and commands, including `source list -n main`; `source list -n relative`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.lldbutil, os; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior; Darwin dSYM generation/loading.

## Integration Points
Same-directory listed companions: Makefile. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

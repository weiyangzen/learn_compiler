# Research: sources/llvm-project/lldb/test/API/macosx/expedited-thread-pcs/TestExpeditedThreadPCs.py

## Purpose
Python LLDB API test driver for debugserver expedited thread PC caching. Source docstring/comment: Test that the expedited thread pc values are not re-fetched by lldb..

## Important APIs/Data Structures
File size: 91 lines. classes: TestExpeditedThreadPCs Python functions/tests/helpers: test_expedited_thread_pcs, cleanup Make variables: file_index.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessDarwin, builds or opens the fixture, drives LLDB through SB APIs and commands, including `log enable -f %s gdb-remote packets`; `log disable gdb-remote packets`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: subprocess, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior; pointer authentication / arm64e support.

## Integration Points
Same-directory listed companions: Makefile, foo.c, main.cpp. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract; remote packet syntax and register numbers are brittle.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

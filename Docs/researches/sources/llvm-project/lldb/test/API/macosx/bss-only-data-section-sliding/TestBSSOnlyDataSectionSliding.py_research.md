# Research: sources/llvm-project/lldb/test/API/macosx/bss-only-data-section-sliding/TestBSSOnlyDataSectionSliding.py

## Purpose
Python LLDB API test driver for Mach-O BSS-only DATA segment sliding. Source docstring/comment: Test that we a BSS-data only DATA segment is slid with other segments..

## Important APIs/Data Structures
File size: 27 lines. classes: TestBSSOnlyDataSectionSliding Python functions/tests/helpers: test_with_python_api.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessDarwin, builds or opens the fixture, drives LLDB through SB APIs and commands, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

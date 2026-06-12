# Research: sources/llvm-project/lldb/test/API/lldbtest.py

## Purpose
Python LLDB API test driver for LLDB API lit/dotest harness integration. Source docstring/comment: Ignore dot files and excluded tests..

## Important APIs/Data Structures
File size: 150 lines. classes: LLDBTest Python functions/tests/helpers: __init__, getTestsInDirectory, execute.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as No named items were detected beyond the file-level contract., builds or opens the fixture, drives LLDB through SB APIs and commands, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: collections, os, re, operator, lit.Test, lit.TestRunner, lit.util, lit.formats.base; LLDB Python/SB API or command interpreter.

## Integration Points
Same-directory listed companions: lit.cfg.py. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
the file is small, so the main risk is silent drift from companion test expectations.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

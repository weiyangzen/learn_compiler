# Research: sources/llvm-project/lldb/test/API/linux/mix-dwo-and-regular-objects/TestMixedDwarfBinary.py

## Purpose
Python LLDB API test driver for mixed split-DWARF and regular DWARF debugging. Source docstring/comment: Testing debugging of a binary with "mixed" dwarf (with/without fission)..

## Important APIs/Data Structures
File size: 40 lines. classes: TestMixedDwarfBinary Python functions/tests/helpers: test_mixed_dwarf.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as no_debug_info_test, add_test_categories(["dwo"]), skipUnlessPlatform(["linux"]), builds or opens the fixture, drives LLDB through SB APIs and commands, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior.

## Integration Points
Same-directory listed companions: Makefile, a.c, b.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
decorator/platform gating controls whether coverage runs.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

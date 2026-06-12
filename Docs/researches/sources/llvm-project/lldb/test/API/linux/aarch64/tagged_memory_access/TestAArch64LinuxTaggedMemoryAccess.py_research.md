# Research: sources/llvm-project/lldb/test/API/linux/aarch64/tagged_memory_access/TestAArch64LinuxTaggedMemoryAccess.py

## Purpose
Python LLDB API test driver for AArch64 top-byte-ignore tagged address handling. Source docstring/comment: Test that "memory read" and "memory find" remove non address bits from.

## Important APIs/Data Structures
File size: 87 lines. classes: AArch64LinuxTaggedMemoryReadTestCase Python functions/tests/helpers: setup_test, test_tagged_memory_read, test_tagged_memory_find.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessArch("aarch64"), skipUnlessPlatform(["linux"]), builds or opens the fixture, drives LLDB through SB APIs and commands, including `memory read`; `memory find`; `run`; `thread list`; `memory read ptr1 ptr2+16`; `memory read ptr2 ptr1+16`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

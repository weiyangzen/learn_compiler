# Research: sources/llvm-project/lldb/test/API/linux/aarch64/mte_tag_access/TestAArch64LinuxMTEMemoryTagAccess.py

## Purpose
Python LLDB API test driver for AArch64 Memory Tagging Extension behavior. Source docstring/comment: Test "memory tag read" and "memory tag write" commands.

## Important APIs/Data Structures
File size: 672 lines. classes: AArch64LinuxMTEMemoryTagAccessTestCase Python functions/tests/helpers: setup_mte_test, test_mte_tag_read, test_mte_tag_write, test_mte_memory_read_tag_display, test_mte_memory_read_tag_display_repeated, test_mte_memory_find.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessArch("aarch64"), skipUnlessPlatform(["linux"]), skipUnlessAArch64MTELinuxCompiler, expectedFailureAll(oslist=["linux"]), builds or opens the fixture, drives LLDB through SB APIs and commands, including `memory tag read`; `memory tag write`; `run`; `thread list`; `memory tag read mte_buf buf+16 32`; `memory tag read not_a_symbol`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support; pointer authentication / arm64e support; MTE-capable kernel/compiler.

## Integration Points
Same-directory listed companions: main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

# Research: sources/llvm-project/lldb/test/API/linux/aarch64/permission_overlay/TestAArch64LinuxPOE.py

## Purpose
Python LLDB API test driver for AArch64 Permission Overlay / protection-key support. Source docstring/comment: Test lldb's support for the AArch64 Permission Overlay extension (POE), which.

## Important APIs/Data Structures
File size: 156 lines. classes: AArch64LinuxPOE Python functions/tests/helpers: test_poe_live, test_poe_core.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessArch("aarch64"), skipUnlessPlatform(["linux"]), skipIfLLVMTargetMissing("AArch64"), builds or opens the fixture, drives LLDB through SB APIs and commands, including `run`; `thread list`; `register read --all`; `register read por_el0`; `expression expr_function()`; `memory region 0`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

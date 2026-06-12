# Research: sources/llvm-project/lldb/test/API/linux/aarch64/non_address_bit_code_break/TestAArch64LinuxNonAddressBitCodeBreak.py

## Purpose
Python LLDB API test driver for AArch64 non-address-bit stripping. Source docstring/comment: Test that "breakpoint set -a" uses the ABI plugin to remove non-address bits.

## Important APIs/Data Structures
File size: 64 lines. classes: AArch64LinuxNonAddressBitCodeBreak Python functions/tests/helpers: do_tagged_break, test_software_break, test_hardware_break.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessArch("aarch64"), skipUnlessPlatform(["linux"]), builds or opens the fixture, drives LLDB through SB APIs and commands, including `breakpoint set -a`; `run`; `thread list`; `breakpoint set -a fnptr`; `continue`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support; pointer authentication / arm64e support.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

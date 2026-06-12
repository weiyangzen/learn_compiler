# Research: sources/llvm-project/lldb/test/API/linux/aarch64/non_address_bit_memory_access/TestAArch64LinuxNonAddressBitMemoryAccess.py

## Purpose
Python LLDB API test driver for AArch64 non-address-bit stripping. Source docstring/comment: Test that lldb removes non-address bits in situations where they would cause.

## Important APIs/Data Structures
File size: 253 lines. classes: AArch64LinuxNonAddressBitMemoryAccessTestCase Python functions/tests/helpers: setup_test, check_cmd_read_write, test_non_address_bit_memory_read_write_cmds, get_ptr_values, check_api_read_write, test_non_address_bit_memory_read_write_api_process, test_non_address_bit_memory_read_write_api_target, test_non_address_bit_memory_caching, test_non_address_bit_memory_corefile, check_reads.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipUnlessArch("aarch64"), skipUnlessPlatform(["linux"]), skipIfLLVMTargetMissing("AArch64"), builds or opens the fixture, drives LLDB through SB APIs and commands, including `run`; `thread list`; `memory write {} {}`; `memory read {}`; `expression -f hex -- *(uint32_t*)buf`; `expression -f hex -- *(uint32_t*)buf_with_non_address`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support; pointer authentication / arm64e support.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract; remote packet syntax and register numbers are brittle.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

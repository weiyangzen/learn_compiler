# Research: sources/llvm-project/lldb/test/API/linux/aarch64/sme_only_registers/TestSMEOnlyRegisters.py

## Purpose
Python LLDB API test driver for AArch64 Scalable Matrix Extension register support. Source docstring/comment: Check handling of registers on an AArch64 Linux system that only has SME. As.

## Important APIs/Data Structures
File size: 587 lines. classes: Mode, ZA, ByteVector, HexValue, SVESIMDRegistersTestCase Python functions/tests/helpers: __str__, __init__, __repr__, as_bytes, reg_names, expected_registers, check_expected_regs_fn, check_expected_regs, skip_if_not_sme_only, setup_test, write_expected_reg_data, lookup_address, get_svls, test_simd_registers_ssve, test_simd_registers_simd, test_expr_restore, test_sme_only_core_simd_za_on_vl_32, test_sme_only_core_streaming_za_off_vl_64.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as lru_cache, no_debug_info_test, skipIf(archs=no_match(["aarch64"])), skipIf(oslist=no_match(["linux"])), skipIfLLVMTargetMissing("AArch64"), builds or opens the fixture, drives LLDB through SB APIs and commands, including `settings set target.run-args {mode} {za} {svl}`; `run`; `thread backtrace`; `register write fpsr {fpsr}`; `register write fpcr {fpcr}`; `register write fpsr 0x{fpcontrol:08x}`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: enum, pprint, functools, itertools, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support; SME/SME2 capable kernel/compiler.

## Integration Points
Same-directory listed companions: Makefile, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; source marker text and line placement are part of the test contract.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

# Research: sources/llvm-project/lldb/test/API/linux/aarch64/sme_core_file/TestAArch64LinuxSMECoreFile.py

## Purpose
Python LLDB API test driver for AArch64 Scalable Matrix Extension register support. Source docstring/comment: Check that LLDB can read Scalable Matrix Extension (SME) data from core files..

## Important APIs/Data Structures
File size: 125 lines. classes: Mode, ZA, AArch64LinuxSMECoreFileTestCase Python functions/tests/helpers: check_corefile, test_sme_core_file_ssve_vl32_svl16_za_enabled, test_sme_core_file_ssve_vl16_svl32_za_disabled, test_sme_core_file_sve_vl16_svl32_za_enabled, test_sme_core_file_sve_vl32_svl16_za_disabled.

## Control Flow
Dotest/lit discovers this `Test*.py` file, applies decorators such as skipIfLLVMTargetMissing("AArch64"), builds or opens the fixture, drives LLDB through SB APIs and commands, including `target create --core `; `register read tpidr2`; `register read vg`; `register read svg`; `register read svcr`; `register read z{}`, and asserts stop reasons, symbols, variables, registers, packets, or output.

## Dependencies
Python imports: lldb, itertools, enum, lldbsuite.test.decorators, lldbsuite.test.lldbtest; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support; SME/SME2 capable kernel/compiler.

## Integration Points
Same-directory listed companions: generate.sh, main.c. It is discovered by `lldbtest.LLDBTest`/dotest and integrates with build artifacts, source markers, LLDB commands, and SB API assertions.

## Risks
exact LLDB command output and diagnostic text are asserted; decorator/platform gating controls whether coverage runs; corefile register/memory fixtures must stay synchronized with expected values.

## Test/Build Signals
dotest/lit discovers the file because it is named `Test*.py`; skip/xfail decorators document expected platform coverage; assertions on LLDB stop reasons, SB values, command output, or process exit status are the primary pass/fail signal.

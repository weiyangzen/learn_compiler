# Research: sources/linux/arch/powerpc/lib/test-code-patching.c

## Purpose
Implements late-init self-tests for the PowerPC text/data patching helpers. It validates branch encoding/decoding, branch relocation, prefixed instruction patching, multi-instruction patching, and scalar data patch helpers.

## Important APIs/Data Structures
Key helpers are `instr_is_branch_to_addr()`, `test_branch_iform()`, `test_branch_bform()`, `test_translate_branch()`, `test_prefixed_patching()`, `test_multi_instruction_patching()`, and `test_data_patching()`. The local `check()` macro reports failures without aborting the full suite.

## Control Flow
`test_code_patching()` runs at `late_initcall` time, prints a start banner, and then executes each focused subtest. Individual tests synthesize instructions with `create_branch*()`, patch them into memory with `patch_instruction()` or `patch_instructions()`, and verify encoded targets, relocation correctness, and buffer contents.

## Dependencies
Depends on `asm/text-patching.h`, vmalloc/vzalloc helpers, `ppc_inst_t` accessors, and prefixed-instruction support for PPC64-only cases.

## Integration Points
This file is the direct integration test for the text-patching primitives used elsewhere in PowerPC code, including MMU hash-table patch sites and runtime instruction replacement.

## Risks
Coverage is strong for encoding boundaries but still relies on in-kernel synthetic buffers, so it does not prove behavior under all execution or concurrency conditions. Because failures only log, silent boot-time neglect is possible if test output is ignored.

## Test/Build Signals
Strong test signal: `late_initcall(test_code_patching)` plus explicit `pr_info` banner. No separate build logic beyond normal arch lib compilation.

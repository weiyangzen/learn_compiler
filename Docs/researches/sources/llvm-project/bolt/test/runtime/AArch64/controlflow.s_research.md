# Research: sources/llvm-project/bolt/test/runtime/AArch64/controlflow.s

## Purpose
This assembly runtime test exercises BOLT relocation handling for many AArch64 control-flow instruction forms.

## Important APIs and Data Structures
Important functions include `test_call_foo`, `main`, `test_branch`, `test_cond_branch`, `test_branch_reg`, `test_branch_zero`, `test_branch_non_zero`, `test_bit_branch_zero`, `test_bit_branch_non_zero`, `test_call`, `test_call_reg`, and `finalize`. The `panic` macro creates faulting paths.

## Control Flow
Execution follows a chain of direct branches, conditional branches, register branches, compare-and-branch, test-bit branches, direct calls, and register calls. BOLT rewrites with old code trapped, so every control-flow relocation must point to rewritten code.

## Dependencies
It depends on AArch64 assembler support, BOLT relocation rewriting, clang linking, and runtime execution on Linux.

## Integration Points
It integrates BOLT's AArch64 relocation backend with real execution coverage across branch encodings.

## Risks
Any missed relocation can jump into a `panic` path or old trapped code. The test intentionally has little FileCheck output, so runtime pass/fail is the main signal.

## Test/Build Signals
Signals are successful `llvm-bolt --use-old-text=0 --lite=0 --trap-old-code` and `%t.bolt` returning zero.

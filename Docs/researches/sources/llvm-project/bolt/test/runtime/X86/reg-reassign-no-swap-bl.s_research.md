# Research: sources/llvm-project/bolt/test/runtime/X86/reg-reassign-no-swap-bl.s

## Purpose
This test reproduces a register-reassignment issue observed in MongoDB: if a basic block uses `%bh`, `%bl` cannot be safely swapped. It verifies that BOLT declines unsafe register reassignment.

## Important APIs/data structures
The assembly defines `main` and `main.cold` with `%rbx`, `%bh`, `%bl`, and `%r12` usage. Embedded `FDATA` models control-flow edges between hot and cold fragments.

## Control flow
`main` initializes registers, writes both high and low byte subregisters, jumps into `main.cold`, and later checks `%rbx` before returning. The cold fragment sets `%bh` and jumps back.

## Dependencies
The test uses `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, and Linux non-PIE execution.

## Integration points
It targets BOLT's `--reg-reassign` pass and its subregister aliasing rules for X86 high-byte registers.

## Risks
Swapping `%bl` while `%bh` is live would corrupt `%rbx` and can create runtime miscompilation. The fixture relies on exact register aliases and should remain X86-specific.

## Test/build signals
`FileCheck` expects `Reg Reassignment Pass: no changes were made`, and `%t.out` must execute successfully.

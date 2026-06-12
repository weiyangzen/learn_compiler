# Research: sources/llvm-project/bolt/test/runtime/AArch64/constant-island-relocations.s

## Purpose
This test verifies that BOLT updates addresses stored in AArch64 constant islands after rewriting code.

## Important APIs and Data Structures
The important labels are `test`, `main`, and `CI`. `CI` stores `.xword test`, and `main` loads it and branches through the loaded address.

## Control Flow
The file assembles and links a non-PIE executable, runs BOLT with old text disabled and old code trapped, then executes the BOLTed binary. Correct relocation means `main` reaches `test` and returns zero.

## Dependencies
It depends on AArch64 assembler/linker relocations, BOLT relocation rewriting, and Linux execution.

## Integration Points
It integrates BOLT's code movement with constant-island data references.

## Risks
If BOLT fails to update the constant island, execution branches to stale or trapped code. The test is sensitive to relocation handling around embedded code-adjacent data.

## Test/Build Signals
Signals are successful execution of `%t.bolt` after `--trap-old-code`; there are no FileCheck text diagnostics.

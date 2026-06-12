# Research: sources/llvm-project/bolt/test/runtime/X86/tail-duplication-constant-prop.s

## Purpose
This assembly test checks BOLT tail duplication with constant-copy propagation enabled. It ensures duplicated tails can eliminate redundant constant moves.

## Important APIs/data structures
The file defines a compact `main` with basic blocks `.BB1` through `.BB5`, register constants in `%rbx` and `%rsi`, and `FDATA` edges that make `.BB2` profitable for duplication.

## Control flow
The actual path initializes `%rbx` and `%rsi`, jumps to `.BB2`, computes `%rax`, and returns. Other blocks provide alternative tails and constants for the optimizer to reason about.

## Dependencies
It depends on `llvm-mc`, `link_fdata`, `%clang`, `llvm-bolt`, and lit's `not` command for expected nonzero execution.

## Integration points
The test targets `--reorder-blocks=ext-tsp`, `--tail-duplication=moderate`, and `--tail-duplication-const-copy-propagation=1`.

## Risks
Incorrect constant propagation across duplicated tails can remove needed assignments or preserve stale values. Layout assertions are brittle to optimizer naming changes.

## Test/build signals
`FileCheck` expects one duplicated block, a specific BB layout, and absence of `mov $0x2, %rbx`; both original and optimized binaries are expected to fail under `not`.

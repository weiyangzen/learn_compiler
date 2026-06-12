# Research: sources/llvm-project/bolt/test/X86/Inputs/ft_to_noop.s

## Purpose
This fixture tests BOLT behavior when fall-through profile edges can be converted into no-op or layout-preserving code around a small conditional branch.

## Important APIs/Data Structures
The file defines `foo` and `main`. Important data structures are the `FDATA` comments that encode function and branch profile counts, labels `LBB00_br`, `LFT0`, and `L2`, plus standard `.cfi_*` frame directives.

## Control Flow
`main` forwards its argument count to `foo`. `foo` initializes a local result, compares its input with `10`, and jumps to `L2` for small values. For larger values, execution falls through a `nop` to `LFT0`, computes `input + 1`, then joins at `L2`, increments once more, and returns.

## Dependencies
The source depends only on x86-64 assembly syntax, assembler CFI support, and BOLT's parser for `FDATA` profile annotations embedded in comments.

## Integration Points
BOLT uses this fixture at the boundary between profile-guided block layout and instruction rewriting. The branch annotations distinguish the taken edge to `L2` from the fall-through edge to `LFT0`, giving the optimizer a reason to preserve or eliminate the explicit no-op region.

## Risks
If BOLT drops the `nop` or rewrites the branch without respecting edge frequencies, the resulting layout may not match the intended profile test. Label stability is also important because the `FDATA` entries reference labels by name.

## Test/Build Signals
The main signal is that the assembler accepts the file and BOLT consumes both branch `FDATA` records. A successful test should show the expected branch-to-fall-through transformation without changing `foo`'s return value.

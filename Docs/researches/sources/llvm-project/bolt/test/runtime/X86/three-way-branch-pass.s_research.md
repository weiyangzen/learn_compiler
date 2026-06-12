# Research: sources/llvm-project/bolt/test/runtime/X86/three-way-branch-pass.s

## Purpose
This X86 assembly test validates BOLT's three-way branch pass and its successor count accounting.

## Important APIs/data structures
The single function `main` contains chained comparisons and conditional branches to `.BB1` and `.BB2`. Embedded `FDATA` provides branch counts and alternative target labels.

## Control flow
`main` initializes `%eax`, compares against one, takes a conditional path through `.BB1`, optionally reaches `.BB2`, and returns zero on the exercised path.

## Dependencies
The test uses `llvm-mc`, `link_fdata`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration points
It specifically enables `--three-way-branch` and checks BOLT's finalized CFG successor reporting.

## Risks
Wrong transformation can invert probabilities or redirect fall-through edges. The test checks diagnostic successor labels and counts, so it depends on BOLT's printed naming.

## Test/build signals
`FileCheck` expects successor sets containing `.Ltmp` and `.LFT` labels with specific counts; both original and optimized binaries must execute successfully.

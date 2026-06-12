# Research: sources/llvm-project/bolt/test/runtime/X86/reg-reassign-swap-cold.s

## Purpose
This X86 runtime test ensures BOLT register reassignment handles split hot/cold function fragments as a unit. It guards against a prior segmentation fault when swapped registers were not applied consistently across fragments.

## Important APIs/data structures
The file defines paired symbols `main` and `main.cold`, uses `%r12` and `%rbx`, and embeds `FDATA` edges that connect hot and cold blocks.

## Control flow
`main` initializes registers and jumps to a cold block. `main.cold` checks `%r12` and returns to a hot block that either returns zero or a failure value.

## Dependencies
It depends on `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, BOLT `--reg-reassign`, and Linux execution.

## Integration points
The fixture exercises BOLT's treatment of function fragments during register ranking and reassignment.

## Risks
Applying reassignment to only one fragment changes the ABI-level meaning of branches back into the parent function. The test also depends on profile annotations being interpreted as one logical function flow.

## Test/build signals
`FileCheck` expects BOLT reg-reassignment stats with `2 functions affected`, and the optimized executable must run without crashing.

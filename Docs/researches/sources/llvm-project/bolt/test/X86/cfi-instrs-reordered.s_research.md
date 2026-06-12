# Research: sources/llvm-project/bolt/test/X86/cfi-instrs-reordered.s

## Purpose
This test validates that BOLT fixes and re-emits CFI when blocks are reordered and epilogues are duplicated or moved.

## Important APIs/Data Structures
The key function under inspection is `_Z10SolveCubicddddPiPd`, while `main` and `_Z5usqrtmP8int_sqrt` provide surrounding code. The observable structures are BOLT lowered instructions annotated with `!CFI` IDs and operations such as `OpDefCfaOffset`, `OpOffset`, and `OpDefCfa`.

## Control Flow
The file models a large optimized numeric program with many loops and calls. `_Z10SolveCubicddddPiPd` has stack setup, multiple computational branches, and epilogues that can be duplicated or rescheduled by BOLT.

## Dependencies
It depends on `llvm-mc`, `llvm-strip`, shared-object linking, `%clangxx`, `llvm-bolt --reorder-blocks=cache --print-after-lowering`, and `FileCheck`.

## Integration Points
It tests BOLT's lowering stage after block reordering, especially CFI placement around prologues, duplicated tails, and moved epilogues.

## Risks
A valid instruction layout can still have invalid unwind state if CFI does not move with stack adjustments and pops. Duplicated epilogues require their own CFA restoration sequence.

## Test/Build Signals
The printed lowered output for `_Z10SolveCubicddddPiPd` must show CFI immediately after `pushq`, `subq`, `addq`, `popq`, `retq`, and final `OpDefCfa` points as checked.


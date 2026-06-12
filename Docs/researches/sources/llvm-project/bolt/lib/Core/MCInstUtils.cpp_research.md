# Research: sources/llvm-project/bolt/lib/Core/MCInstUtils.cpp

## Purpose

This file implements `MCInstReference`, a utility for referring back to an instruction either inside a CFG basic block or inside a raw binary-function instruction map. It can locate an instruction, compute its current address, and print a diagnostic reference.

## Important APIs and Data Structures

- `MCInstReference::get(const MCInst &, const BinaryFunction &)` finds the owning location and returns a block-backed or function-map-backed reference.
- `MCInstReference::computeAddress(const MCCodeEmitter *)` computes the instruction address from function address plus block/function offset.
- `MCInstReference::print` renders either `MCInstBBRef` or `MCInstBFRef`.
- `RefInBB` stores a `BinaryBasicBlock` pointer and an instruction index.
- `RefInBF` stores a `BinaryFunction` pointer and iterator into the raw instruction map.
- A static assertion requires `BinaryBasicBlock::const_iterator` to be `std::vector<MCInst>::const_iterator`.

## Control Flow

`get` first checks whether the function has CFG form. In CFG form, it scans all basic blocks and instructions by address comparison with the target `MCInst`. Without CFG, it scans `BF.instrs()` and stores the matching iterator. `computeAddress` asserts the reference is nonempty, then for block references computes the basic-block start address and calls `BinaryContext::computeCodeSize` from the first instruction up to the referenced instruction. For raw references it adds the stored instruction-map offset to the function address.

## Dependencies

The file depends on `MCInstUtils.h`, `BinaryBasicBlock`, `BinaryFunction`, `BinaryContext`, and optionally `MCCodeEmitter` for instruction-size calculation.

## Integration Points

Any analysis that stores an instruction identity across transformations can use `MCInstReference` to recover addresses or print context. It is tied to `BinaryFunction`'s two representations: pre-CFG raw offset map and CFG basic-block vectors.

## Risks

Lookup is linear and compares instruction object addresses, so it only works while the original `MCInst` object remains alive and unmoved. The contiguous-vector static assertion is essential because `computeAddress` treats `MCInst *` values as iterators over a block. If instructions are inserted before a referenced instruction after the reference is created, the stored block index/address calculation must still correspond to the current object position.

## Test and Build Signals

Build failure of the static assertion would immediately signal incompatible basic-block storage. Tests should cover CFG and non-CFG functions, address computation after variable-size instructions, missing-instruction assertions in debug builds, and print formatting for null and non-null references.

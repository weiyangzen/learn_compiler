# Research: sources/llvm-project/bolt/lib/Passes/Aligner.cpp

## Purpose
`Aligner.cpp` implements `AlignerPass`, which assigns function and hot basic-block alignment constraints. Its goal is to improve instruction fetch and branch-target layout while bounding padding bytes through configurable maximums.

## Important APIs/Data Structures
- `AlignerPass::runOnFunctions(BinaryContext &BC)` is the pass entry point.
- `alignCompact(BinaryFunction &, const MCCodeEmitter *)` computes hot and cold sizes and caps max alignment bytes by fragment size.
- `alignMaxBytes(BinaryFunction &)` applies a fixed max-byte cap.
- `AlignerPass::alignBlocks(BinaryFunction &, const MCCodeEmitter *)` aligns hot blocks based on execution counts, fall-through counts, and block size.
- `AlignHistogram`, `AlignHistogramMtx`, and `AlignedBlocksCount` collect debug-only statistics.

## Control Flow
The pass requires relocations. Each function is processed in parallel with a function-local independent code emitter. Depending on `-use-compact-aligner`, it applies either compact function alignment or fixed max-byte alignment. If block alignment is enabled and existing alignment is not being preserved, it examines layout order, compares block execution count against a threshold relative to the function count, avoids aligning mostly fall-through blocks, computes block size, and assigns block alignment plus a max-byte budget.

## Dependencies
The pass depends on `BinaryFunction` alignment setters, `BinaryBasicBlock` profile and branch information, `BinaryContext::computeCodeSize`, `MCCodeEmitter`, and `ParallelUtilities`.

## Integration Points
The pass prepares metadata consumed by later layout/emission code rather than directly inserting padding. It observes global options such as `AlignBlocks`, `PreserveBlocksAlignment`, and `AlignFunctions`, and it is architecture-aware for AArch64 no-profile cold-code behavior.

## Risks
- Alignment decisions rely on valid profile data; stale profile can waste padding or miss hot targets.
- The compact mode uses emitted-size estimates, so emitter accuracy matters.
- Cold-code alignment on AArch64 is intentionally minimized for no-profile functions to avoid veneer growth; changing that heuristic can regress range and size behavior.
- Debug statistics are protected by a mutex only in debug blocks.

## Test/Build Signals
Build coverage is through `LLVMBOLTPasses`. Tests should verify function alignment metadata, compact byte caps for hot/cold fragments, block alignment threshold behavior, `-preserve-blocks-alignment`, no-relocation early exit, and AArch64 no-profile minimum-alignment behavior.

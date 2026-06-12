# Research: sources/llvm-project/bolt/lib/Passes/FixRISCVCallsPass.cpp

## Purpose
`FixRISCVCallsPass.cpp` implements a RISC-V relocation-mode pass that canonicalizes direct calls and linker-style RISC-V call instruction pairs. It converts recognized forms into BOLT-created call or tail-call instructions while preserving annotations.

## Important APIs/Data Structures
- `FixRISCVCallsPass::runOnFunctions(BinaryContext &BC)` gates on `BC.isRISCV()` and `BC.HasRelocations`.
- `FixRISCVCallsPass::runOnFunction(BinaryFunction &BF)` scans instructions and edits call forms.
- `MCPlusBuilder` methods include `isCall`, `isIndirectCall`, `isRISCVCall`, `getTargetSymbol`, `isTailCall`, `createCall`, `createTailCall`, `createNoop`, and `moveAnnotations`.

## Control Flow
The pass runs functions in parallel with instruction-linear scheduling. For each instruction, it first normalizes an already-recognized direct non-indirect call into a target-created call/tail call. Otherwise it looks ahead one instruction for a RISC-V call pair. If found, it turns the first instruction into a NOP, rewrites the second as a call or tail call to the target symbol, moves annotations from the old call instruction, and advances past the pair.

## Dependencies
The pass depends on RISC-V target semantics in `MCPlusBuilder`, BOLT basic-block mutation, MC context locking for instruction creation, and `ParallelUtilities`.

## Integration Points
It runs before later passes that expect canonical BOLT call/tail-call instructions. By preserving annotations, it keeps metadata needed by BAT, profile, or relocation-aware passes.

## Risks
- The pass asserts that direct call targets are discoverable.
- Rewriting the first instruction of a RISC-V call pair to NOP relies on later cleanup or emission handling.
- Only relocation-enabled RISC-V binaries are processed.
- Lookahead logic is block-local and does not handle split pairs across blocks.

## Test/Build Signals
Tests should include ordinary direct calls, tail calls, indirect calls that must be skipped, recognized two-instruction RISC-V call pairs, annotation preservation, and no-op behavior outside RISC-V relocation mode. Build coverage is through `LLVMBOLTPasses`.

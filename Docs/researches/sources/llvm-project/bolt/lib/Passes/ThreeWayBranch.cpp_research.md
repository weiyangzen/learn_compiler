# Research: sources/llvm-project/bolt/lib/Passes/ThreeWayBranch.cpp

## Purpose
This file implements the `ThreeWayBranch` pass, an X86-specific branch-layout optimization for nested two-way conditional branches that collectively select among three endpoints. It rewrites branch conditions and successor order so the most frequent path falls through more favorably.

## Important APIs and Data Structures
The main methods are `shouldRunOnFunction`, `runOnFunction`, and `runOnFunctions`. The pass uses `BinaryBasicBlock` successor APIs, branch-count metadata, `MCPlusBuilder` condition-code APIs, and `MCContext` for branch condition replacement.

Temporary data is a vector of `(BinaryBasicBlock *, condition-code)` pairs representing the three endpoints and the condition needed to branch to each one.

## Control Flow
`runOnFunctions` requires X86 and iterates all functions that do not contain packed instructions. `runOnFunction` snapshots the function layout, then looks for hot blocks with two successors and no jump table where one successor is a one-instruction conditional branch with two successors and a single predecessor.

For each match, the pass computes condition codes for the first, second, and third endpoints using inversion and logical-or helpers. If all are valid, it sorts endpoints by execution count, rewires the first and second branch blocks, updates the second branch execution count, and replaces the two branch conditions so the highest-count endpoint and the next branch block are arranged according to the chosen fallthrough strategy.

## Dependencies
The file depends on `ThreeWayBranch.h`, BOLT CFG APIs, and target-specific branch condition manipulation through `BC.MIB`. It is explicitly limited to X86.

## Integration Points
The pass integrates with branch-info profile counts and mutates CFG successor lists and branch instruction condition codes. It expects later passes and emission to honor the updated branch targets and successor order.

## Risks
The transformation is condition-code sensitive. Incorrect logical composition or inversion would change semantics. It assumes the second branch block has one instruction and one predecessor so rewiring is local. Packed instructions disable the pass because they likely constrain instruction layout or semantics. Execution counts of endpoints drive ordering, so missing or stale profile data can reduce benefit.

## Test and Build Signals
Runtime signal is `BOLT-INFO: number of three way branches order changed: ...`; non-X86 execution exits with an error. Tests should cover both cases where the second branch is the true or false successor, invalid condition-code rejection, single-predecessor enforcement, packed-instruction skip, endpoint sorting by count, and CFG/branch target correctness after rewriting.

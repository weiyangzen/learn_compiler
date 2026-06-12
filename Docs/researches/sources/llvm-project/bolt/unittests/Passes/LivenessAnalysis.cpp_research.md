# Research: sources/llvm-project/bolt/unittests/Passes/LivenessAnalysis.cpp

## Purpose
This unit test validates AArch64 liveness analysis and register scavenging behavior for a small synthetic control-flow graph.

## Important APIs/data structures
The fixture initializes a `BinaryContext` with `MCPlusBuilder`. The test uses `BinaryFunction`, `BinaryBasicBlock`, `BinaryFunctionCallGraph`, `RegAnalysis`, `DataflowInfoManager`, liveness `BitVector`s, and global option `opts::AssumeABI`.

## Control flow
The AArch64 test builds three basic blocks with entry, fall-through, and target edges, inserts a move, conditional branch, add, and return, constructs call graph and register analysis, then checks live-in/live-out sets and `scavengeRegFromState` at each instruction.

## Dependencies
It depends on AArch64 target headers, BOLT pass dataflow and register analysis, LLVM object/DWARF setup, and gtest.

## Integration points
The test exercises register liveness data used by rewriting and instrumentation passes that need scratch registers.

## Risks
The expected scavenged registers assume ABI parameter/live-out defaults and AArch64 register ordering. Global `AssumeABI` mutation can affect other tests if not reset.

## Test/build signals
Passing assertions confirm parameter registers are live-in, return registers are live-out, and specific live-state transitions around `x0`, `x8`, and `x9`.

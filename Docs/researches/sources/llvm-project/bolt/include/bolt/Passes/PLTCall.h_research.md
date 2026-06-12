# Research: sources/llvm-project/bolt/include/bolt/Passes/PLTCall.h

## Purpose
Declares a pass that optimizes calls through the Procedure Linkage Table. It can be configured to avoid optimization, optimize hot PLT calls, or optimize all PLT calls.

## Important APIs/Data Structures
`PLTCall` derives from `BinaryFunctionPass` and defines `OptType` values `OT_NONE`, `OT_HOT`, and `OT_ALL`. It exposes `getName()` as `plt-call-optimization`, `shouldPrint()`, and `runOnFunctions()`.

## Control Flow
The pass scans functions for PLT-directed call sites and rewrites or annotates them according to the selected optimization mode and hotness policy.

## Dependencies
Depends on `BinaryPasses.h`, symbol/PLT recognition in `BinaryContext`, profile hotness when using hot-only mode, and target call rewriting support.

## Integration Points
Works after symbol and relocation discovery and before final code emission. It interacts with call graph/profile consumers because direct or optimized PLT calls can affect call edge classification.

## Risks
PLT behavior involves dynamic linking semantics; unsafe rewrites can bypass interposition or lazy binding assumptions. Hot-only mode depends on reliable profile data.

## Test/Build Signals
Signals include transformed PLT call sites in disassembly, no changes under `OT_NONE`, expected filtering under `OT_HOT`, and preserved dynamic linking behavior in execution tests.

# Research: sources/llvm-project/bolt/include/bolt/Passes/StackPointerTracking.h

## Purpose
Defines stack/frame pointer tracking as a dataflow analysis over `(SP offset, FP offset)` relative to CFA. It models pushes, pops, SP/FP moves, stack expressions, and landing-pad GNU args adjustments.

## Important APIs/Data Structures
`StackPointerTrackingBase<Derived>` derives from `DataflowAnalysis<Derived, std::pair<int,int>>`. It defines sentinel states `EMPTY` and `SUPERPOSITION`, `HasFramePointer`, confluence helpers, `computeNextSP()`, and `computeNextFP()`. `StackPointerTracking` is the concrete derived class.

## Control Flow
Entry blocks start with SP offset `-8` and unknown FP; other blocks start unknown. Confluence agrees on identical values or moves to superposition. Transfer handles push/pop sizes, moves between SP and FP, evaluated stack offset expressions, and frame-pointer escape detection.

## Dependencies
Depends on `DataflowAnalysis.h`, `MCPlusBuilder` stack helpers, target register info, instruction descriptors, and command-line timing declarations.

## Integration Points
Used by `FrameAnalysis`, `StackAllocationAnalysis`, `StackLayoutModifier`, and shrink wrapping to reason about CFA-relative addressing and create correct stack accesses.

## Risks
Unknown/superposed states intentionally reduce precision; treating them as concrete would be unsafe. The entry `-8` convention is ABI-sensitive. Complex stack arithmetic can force superposition and block optimizations.

## Test/Build Signals
Signals include expected `(SP, FP)` prints, `HasFramePointer` detection on frame setup/escapes, correct leave/push/pop modeling, and safe fallback to unknown/superposition on complex expressions.

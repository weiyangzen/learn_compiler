# Research: sources/llvm-project/bolt/include/bolt/Passes/StackAllocationAnalysis.h

## Purpose
Declares a forward dataflow analysis that tracks stack allocation state relative to the CFA using `StackPointerTracking`. It models stack allocation/deallocation effects across normal and landing-pad control flow.

## Important APIs/Data Structures
`StackAllocationAnalysis` derives from `InstrsDataflowAnalysis` with `BitVector` state and stores a `StackPointerTracking &SPT`. It declares preflight, starting state, confluence, kill, landing-pad confluence, and `computeNext()` hooks.

## Control Flow
The analysis initializes tracked stack-allocation expressions, propagates them forward with confluence, kills deallocated stack regions through `doKill()`, adjusts landing-pad state for invoke-specific stack behavior, and annotates states as `StackAllocationAnalysis`.

## Dependencies
Depends on `DataflowAnalysis.h`, `StackPointerTracking`, BOLT CFG, and target stack adjustment recognition.

## Integration Points
Managed by `DataflowInfoManager` and used by stack/frame transformations that need to know which stack allocations are available or invalidated at each instruction.

## Risks
Stack pointer tracking states can be unknown or superposed; propagating precise allocation state through those cases risks unsound stack-slot assumptions. Exception edges require special handling through `doConfluenceWithLP()`.

## Test/Build Signals
Signals include correct states after pushes/pops/deallocations, correct invoke/landing-pad behavior, and no optimization relying on allocations when SPT state is unknown.

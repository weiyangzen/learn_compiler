# Research: sources/llvm-project/bolt/include/bolt/Passes/ReachingDefOrUse.h

## Purpose
Defines a template dataflow analysis for reaching register definitions or reaching register uses. With `Def=true` it propagates definitions forward; with `Def=false` it propagates uses backward to their definitions.

## Important APIs/Data Structures
`ReachingDefOrUse<Def>` derives from `InstrsDataflowAnalysis` with backward direction `!Def`. It stores a `RegAnalysis` reference and optional tracked physical register. Public helpers include `isReachedBy()`, `doesAReachesB()`, and `run()`.

## Control Flow
The analysis indexes all instructions, starts with empty sets, uses union confluence, kills tracked expressions when the current instruction fully clobbers their touched registers, and gens the current instruction when it is relevant to the optional tracked register.

## Dependencies
Depends on `DataflowAnalysis.h`, `RegAnalysis`, target register aliases from `MCPlusBuilder`, and command-line timing option declarations.

## Integration Points
Cached by `DataflowInfoManager` as reaching defs and reaching uses. Used by register and stack optimizations that need use-def or def-use relationships at the binary instruction level.

## Risks
The kill rule is conservative and can produce use-def links that may not exist when clobber information is imprecise. Without `TrackingReg`, tracking every instruction can be permissive and expensive.

## Test/Build Signals
Signals include expected `ReachingDefs` or `ReachingUses` annotation names, correct links across aliases and calls, and changed answers when a specific tracking register is supplied.

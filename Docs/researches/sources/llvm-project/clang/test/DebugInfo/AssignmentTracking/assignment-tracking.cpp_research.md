# Research: sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/assignment-tracking.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/assignment-tracking.cpp`
Purpose: core regression suite for emitting assignment-tracking metadata/intrinsics in IR when forced on. Important symbols are `#dbg_assign`, `!DIAssignID`, functions like `zeroInit`, `memcpyInit`, `setField`, `sharedAlloca`, and the local-variable metadata anchors; integration is Clang IRGen feeding LLVM assignment tracking. Risk/study: this file is the best source here for how stores, memcpys, fragments, and shared allocas are annotated.

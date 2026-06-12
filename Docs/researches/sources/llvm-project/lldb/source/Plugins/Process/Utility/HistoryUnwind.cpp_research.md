# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/HistoryUnwind.cpp

## Purpose
`HistoryUnwind.cpp` implements an `Unwind` provider backed by a fixed vector of historical PCs. It converts recorded call or return addresses into stack-frame information.

## Important APIs/data structures
The file implements `HistoryUnwind`, `DoClear`, `DoCreateRegisterContextForFrame`, `DoGetFrameInfoAtIndex`, and `DoGetFrameCount`. It stores `m_pcs` and `m_pc_type`.

## Control flow
Frame count equals the PC vector size. For each valid frame index, CFA is set to the frame index, PC comes from `m_pcs`, and `BehavesLikeZerothFrame` is derived from `HistoryPCType`.

## Dependencies
It depends on `HistoryUnwind.h`, `RegisterContextHistory.h`, `StackFrame`, `Thread`, `Process`, and `Target`.

## Integration points
`HistoryThread` owns this unwinder and delegates register-context creation and frame lookup to it.

## Risks
The synthetic CFA is not a real stack address. The lock is also released immediately in `DoGetFrameInfoAtIndex`, matching an existing FIXME pattern.

## Test/build signals
Extended-backtrace tests should validate frame counts, PC ordering, and `HistoryPCType` behavior for returns, calls, and no-zeroth-frame modes.

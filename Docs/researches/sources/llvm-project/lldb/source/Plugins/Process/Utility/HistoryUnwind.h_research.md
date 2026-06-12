# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/HistoryUnwind.h

## Purpose
`HistoryUnwind.h` declares the synthetic unwinder used for historical backtraces.

## Important APIs/data structures
`class HistoryUnwind : public Unwind` exposes a constructor from `Thread`, saved PCs, and `HistoryPCType`. It overrides `DoClear`, `DoCreateRegisterContextForFrame`, `DoGetFrameInfoAtIndex`, and `DoGetFrameCount`.

## Control flow
The class has no dynamic unwinding algorithm. It serves saved PC entries directly through the `Unwind` virtual interface.

## Dependencies
It depends on `lldb/Target/Unwind.h`, `<vector>`, and LLDB private types.

## Integration points
`HistoryThread` constructs it to back synthetic stack-frame lists for extended backtraces.

## Risks
Because it exposes recorded PCs as unwind frames, consumers must distinguish historical frames from live process state.

## Test/build signals
Build coverage is through ProcessUtility. Tests should cover frame count, invalid frame indices, register context generation, and `DoClear`.

# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/HistoryThread.cpp

## Purpose
`HistoryThread.cpp` implements a synthetic `Thread` representing an older backtrace from process history rather than a currently executing thread.

## Important APIs/data structures
It implements construction, destruction, `GetRegisterContext`, `CreateRegisterContextForFrame`, `GetStackFrameList`, and `GetExtendedBacktraceOriginatingIndexID`. State includes saved PCs, queue/thread names, queue ID, an extended unwind token, and a lazily created `StackFrameList`.

## Control flow
Construction creates a `HistoryUnwind` from the saved PC list. Register context creation wraps a PC in `RegisterContextHistory`. Frame list creation is lazy and guarded by a mutex, though the lock is currently released immediately after acquisition.

## Dependencies
It depends on `HistoryThread.h`, `HistoryUnwind.h`, `RegisterContextHistory.h`, `Process`, `StackFrameList`, and LLDB logging.

## Integration points
Extended backtrace providers use this class to expose historical call stacks through the same `Thread` and `StackFrameList` APIs as live threads.

## Risks
The FIXME lock pattern means frame-list lazy initialization is not fully protected. Synthetic PCs must be interpreted carefully because they may be return addresses rather than current instruction addresses.

## Test/build signals
Extended-backtrace tests, history unwind tests, and object-lifetime logging paths validate this file.

# Research: sources/llvm-project/lldb/include/lldb/Target/Unwind.h

## Purpose

`Unwind.h` declares the abstract, thread-owned stack unwinding interface used to enumerate frames and create register contexts.

## Important APIs and Data Structures

- `Unwind` stores a `Thread &` and a recursive mutex.
- Public synchronized APIs include `Clear()`, `GetFrameCount()`, `GetFramesUpTo()`, `GetFrameInfoAtIndex()`, `CreateRegisterContextForFrame()`, and `GetThread()`.
- Derived classes implement `DoClear()`, `DoGetFrameCount()`, `DoGetFrameInfoAtIndex()`, and `DoCreateRegisterContextForFrame()`.

## Control Flow

Public methods acquire `m_unwind_mutex` and delegate to virtual `Do*` methods. `GetFramesUpTo()` repeatedly requests frame info until the target index or first failure, using a zeroth-frame behavior flag for frame 0.

## Dependencies

The header depends on `Thread`, `StackFrame`, `RegisterContextSP`, LLDB address types, and the C++ recursive mutex.

## Integration Points

Concrete unwinders such as `UnwindLLDB` implement this base for LLDB stack frames. Stack-frame list code uses it to retrieve CFA/PC pairs and register contexts.

## Risks

Derived implementations must be safe under recursive locking and avoid deadlocks with thread/frame locks. `GetFramesUpTo()` calls `DoGetFrameInfoAtIndex()` without taking the public lock around the whole loop, so derived methods must still maintain internal consistency.

## Test/Build Signals

Signals include frame count stability, correct CFA/PC retrieval per frame, register context creation for each frame, clear invalidating cached frames, and no lock-order deadlocks during stack inspection.

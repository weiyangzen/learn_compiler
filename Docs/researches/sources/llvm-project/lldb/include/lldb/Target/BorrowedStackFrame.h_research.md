# Research: sources/llvm-project/lldb/include/lldb/Target/BorrowedStackFrame.h

## Purpose
`BorrowedStackFrame.h` declares a `StackFrame` wrapper that delegates most behavior to an existing frame while overriding frame indices. It supports synthetic or reordered stack views without copying all frame state.

## Important APIs/Data Structures
`BorrowedStackFrame` derives from `StackFrame` and stores `m_borrowed_frame_sp`, `m_new_frame_index`, and `m_new_concrete_frame_index`. It overrides frame identity, code address, variable lookup, value lookup, language, symbol display, recognized-frame, and classification APIs. `GetBorrowedFrame()` exposes the underlying frame.

## Control Flow
Construction receives a borrowed `StackFrameSP`, a new logical frame index, and an optional concrete index. Calls normally forward to the borrowed frame. `GetFrameIndex` and `GetConcreteFrameIndex` return the replacement indices, with special handling noted for inline frames. Type identification flows through `isA` and `classof`.

## Dependencies
The header depends directly on `lldb/Target/StackFrame.h` and transitively on stack-frame-related LLDB types, `Status`, `VariableList`, `ValueObject`, `StructuredData`, and language enums.

## Integration Points
This class integrates with stack-list presentation, synthetic frame providers, borrowed historical frames, frame recognizers, expression variable lookup, and code paths that rely on stable frame indices.

## Risks
Delegating nearly all methods means lifetime and consistency depend on the borrowed frame remaining valid. Incorrect concrete-frame index handling can confuse inline-frame navigation. Since a borrowed frame can report different indices from the underlying object, clients that compare by pointer and index must account for this wrapper.

## Test/Build Signals
Tests should verify delegated variable lookup, function names, language data, stack IDs, inline-frame behavior, and `GetBorrowedFrame`. Build failures will surface if `StackFrame` adds pure virtual methods not mirrored here.

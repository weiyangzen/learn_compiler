# Research: sources/llvm-project/lldb/source/Target/BorrowedStackFrame.cpp

## Purpose
Provides a `StackFrame` wrapper that reuses another frame's execution data while presenting a different logical frame index and, optionally, concrete-frame index.

## Important APIs/data structures
`BorrowedStackFrame` stores `m_borrowed_frame_sp`, `m_new_frame_index`, and `m_new_concrete_frame_index`. It has LLVM-style class ID support through `ID`, `isA`, and `classof`.

## Control flow
The constructor initializes the base `StackFrame` from the borrowed frame's thread, register context, stack ID, PC, and symbol context. Almost every virtual accessor delegates to the borrowed frame; only logical index accessors and concrete index handling are overridden locally.

## Dependencies
Depends on `StackFrame`, `Thread`, `RegisterContext`, `StackID`, symbol context, variable/value APIs, and language-specific frame data.

## Integration points
Used when LLDB needs to present a frame from one stack frame list in another context, such as synthesized or provider-driven frame views, without duplicating register and symbol state.

## Risks
The FIXME on concrete frame index means inlined-frame mapping can be approximate. Mutating operations such as `ChangePC` affect the borrowed frame. Lifetime correctness depends on holding the borrowed `StackFrameSP`.

## Test/build signals
Signals include scripted/synthetic frame tests, frame index display tests, and value/register access through borrowed frames.

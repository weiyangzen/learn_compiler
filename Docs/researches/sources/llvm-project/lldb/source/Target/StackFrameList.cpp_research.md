# Research: sources/llvm-project/lldb/source/Target/StackFrameList.cpp

## Purpose
`StackFrameList.cpp` implements LLDB's lazy per-thread stack-frame container. It materializes concrete unwind frames on demand, optionally expands inlined call sites into visible frames, synthesizes artificial tail-call frames from call graph metadata, preserves frame objects across stops when stack IDs still match, and manages selected/hidden frame presentation.

## Important APIs and Data Structures
- `StackFrameList` owns `m_frames`, links to a `Thread`, tracks the previous frame list, records fetched concrete-frame progress, and stores current inlined-depth state guarded by `m_inlined_depth_mutex`.
- `SyntheticStackFrameList` subclasses `StackFrameList` and delegates lazy frame creation to a `SyntheticFrameProvider`, while keeping an input parent frame list active on the thread.
- `CallDescriptor` and `CallSequence` represent artificial tail-call path entries discovered from `Function` and `CallEdge` metadata.
- Public frame accessors include `GetFrameAtIndex`, `GetFrameWithConcreteFrameIndex`, `GetFrameWithStackID`, `GetNumFrames`, `GetStatus`, and `Dump`.
- Selection helpers include `SelectMostRelevantFrame`, `GetSelectedFrameIndex`, `SetSelectedFrame`, `SetSelectedFrameByIndex`, `ClearSelectedFrameIndex`, and `SetDefaultFileAndLineToSelectedFrame`.

## Control Flow
Frame creation is lazy. `GetFrameAtIndex` first checks cached frames under a reader lock, adjusts for the current inlined depth, and calls `GetFramesUpTo` only when the requested visible index has not been materialized. `GetFramesUpTo` takes a writer lock, avoids invalid threads, chooses concrete-only fetching when inline frames are hidden, and otherwise calls `FetchFramesUpTo`.

Concrete-only fetching asks `Thread::GetUnwinder().GetFramesUpTo`, resizes `m_frames`, and defers actual `StackFrame` object construction. Full fetching walks concrete unwind indexes, creates frame zero from the register context or unwinder, creates later frames from `Unwind::GetFrameInfoAtIndex`, checks debugger interrupts after frame zero, synthesizes tail-call frames before appending the newly found concrete frame, and then synthesizes inline frames from each concrete frame's block/function symbol context.

Tail-call synthesis starts from the previous visible frame and the next concrete frame. `FindInterveningFrames` resolves the first non-tail call edge by return PC, then runs a DFS over tail-calling edges to find a unique path to the previous function. Each path element becomes an artificial `StackFrame` with the next frame's concrete index.

When all frames are fetched, the current list merges matching suffix frames from `m_prev_frames_sp` by comparing `StackID`s. Matching previous frames are updated from current frames and installed into the new list to preserve stable frame object pointers and cached frame state.

Synthetic frame lists call the provider for each requested index, assign unique CFAs to synthetic frames that need a distinct `StackID`, set each frame's frame-list identifier, and stop when the provider returns an error.

## Dependencies
This file depends on LLDB target objects (`Thread`, `Process`, `Target`, `Unwind`, `RegisterContext`, `StackFrame`, `StopInfo`, `SyntheticFrameProvider`), symbol objects (`Function`, `Block`, `Symbol`, `CallEdge`, `SymbolContext`), debugger/source-manager services, logging, policies, locks, and LLVM utilities such as `scope_exit`, `SmallPtrSet`, reverse iteration, and interrupt checks.

## Integration Points
`Thread` owns and queries `StackFrameList` instances for public stack operations. `Unwind` supplies concrete frame PC/CFA data, `StackFrame` consumes symbol contexts and register contexts, `StopInfo` suggests relevant stack or inline-frame indexes, frame recognizers can nominate a most-relevant frame, and `SourceManager` receives default file/line updates when the selected frame changes. Synthetic providers plug in through `SyntheticStackFrameList` and must see their parent frame list through `Thread::PushProviderFrameList`.

## Risks
Lazy fetching is lock-sensitive: reader/writer lock boundaries protect `m_frames`, while selected-frame state has a separate recursive mutex. Re-entering frame fetching from synthetic providers or frame recognizers can deadlock if the active provider frame list is wrong or private-state policy checks are bypassed.

Inline-frame index adjustment is subtle because user-visible indexes can differ from concrete unwind indexes. Incorrect current inlined-depth invalidation can hide or misselect frame zero. Tail-call synthesis is intentionally conservative; ambiguous call graph paths, missing function metadata, unresolved callees, or architectures whose stacks do not grow downward can produce missing artificial frames rather than unsafe guesses. Synthetic PC-less frames require unique CFAs to avoid `StackID` collisions.

## Test/Build Signals
Build coverage must compile with the LLDB Target, Symbol, Breakpoint, and Utility dependencies used here. Runtime signals should include stack backtrace tests for lazy frame creation, inline-frame display and selection, tail-call artificial frames, interruptible long backtraces, hidden-frame markers, selected-frame source-manager updates, frame-object preservation across stops, and scripted or C++ synthetic frame providers fetched incrementally.

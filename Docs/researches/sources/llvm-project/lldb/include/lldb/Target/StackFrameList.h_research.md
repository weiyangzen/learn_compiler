# Research: sources/llvm-project/lldb/include/lldb/Target/StackFrameList.h

## Purpose
`StackFrameList.h` defines the per-thread container and lazy provider for stack frames. It manages visible versus concrete frame indices, inline frame synthesis, tail-call frame synthesis, selected frame state, hidden frame markers, frame fetching, previous-frame reuse, and synthetic frame provider wrapping.

## Important APIs/Data Structures
`StackFrameList` inherits `enable_shared_from_this`. Public APIs include `GetNumFrames`, `GetFrameAtIndex`, `GetFrameWithConcreteFrameIndex`, `GetFrameWithStackID`, selected-frame setters/getters, hidden-frame adjacency queries, frame marker formatting, visible-index conversion, inline-depth calculation, default file/line update, `Clear`, `Dump`, pointer-to-shared-pointer lookup, `GetStatus`, all-frames-fetched query, thread access, and list identifier access.

Protected APIs support scripted/synthetic construction with `SetFrameAtIndex`, lazy fetching via `GetFramesUpTo`, inline-depth helpers, `SelectMostRelevantFrame`, and virtual `FetchFramesUpTo`.

State includes thread reference, previous frame list, reader/writer mutex, separate inline-depth mutex, frame vector, optional selected frame index guarded by recursive mutex, concrete frame fetch count, current inline depth and PC, immutable inline-frame display setting, and list identifier.

`SyntheticStackFrameList` wraps another frame list and a `SyntheticFrameProviderSP`, overriding `FetchFramesUpTo` to lazily provide transformed frames.

## Control Flow
Most public lookups take a shared list lock, check if enough frames are already cached, and escalate through `GetFramesUpTo` when more frames must be realized. Fetching concrete frames uses unwinding, then may synthesize inline frames or tail-call frames while holding the writer lock.

Selected-frame logic avoids running recognizers unless this is a user-facing selected-frame query and no frame has already been selected. Recognizer-based most-relevant-frame selection can call arbitrary user code, so it is separated from list lock holding.

Synthetic frame lists delegate frame production to a provider or the input real frame list, allowing scripted or plugin-provided frame transformations.

## Dependencies
The header depends on `StackFrame`, LLVM `RWMutex`, STL memory/mutex/vector, `Thread`, `ScriptedThread`, `SyntheticFrameProvider`, `StackID`, `Stream`, and LLDB frame-list identifiers.

## Integration Points
`Thread` owns or exposes `StackFrameList`. `UnwindLLDB` and register contexts produce concrete frames. `StackFrameRecognizerManager` influences selected/relevant and hidden frame behavior. Scripted thread/frame provider code uses protected construction APIs. Target source manager uses selected frame to set default file and line.

## Risks
Lazy fetching and lock escalation are concurrency-sensitive. Recognizer callbacks must not run while holding the list mutex. Inline-depth state is intentionally separate but must stay consistent with frame vector and current PC. Previous-frame reuse is heuristic and can be wrong if unwinding failed or the process changed unexpectedly.

Hidden frame markers include Unicode variants and need fallback behavior for unsupported terminals. Synthetic providers can recursively wrap frame lists, so provider ID/list ID correctness matters to avoid execution-context cycles.

## Test/Build Signals
Tests should cover lazy frame fetching, fetching beyond stack end, inline frame synthesis, tail-call synthesis, concrete versus visible indices, selected frame persistence, recognizer-driven most relevant frame selection, hidden-frame markers and status output, clearing, previous-frame reuse, interruption handling during fetch, scripted frame insertion, and synthetic provider wrapping.

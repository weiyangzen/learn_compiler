# Research: sources/llvm-project/lldb/source/Target/StackID.cpp

## Purpose
`StackID.cpp` implements the identity and ordering rules LLDB uses to compare stack frames across stack lists. A `StackID` combines a program counter, canonical frame address, metadata-preserving CFA, and optional symbol context scope so LLDB can find equivalent frames and preserve frame objects across stops.

## Important APIs and Data Structures
- `StackID::StackID` initializes PC/CFA values and canonicalizes them through `Process::FixCodeAddress` and `Process::FixDataAddress` when a process is available.
- `SetPC` and `SetCFA` update canonicalized addresses; `SetCFA` also preserves the original metadata-bearing CFA in `m_cfa_with_metadata`.
- `Dump` prints PC, CFA, raw symbol-scope pointer, and a block or symbol id when the scope can calculate a `SymbolContext`.
- Operators `==`, `!=`, and `<` define equality and ordering for stack-frame lookup and merging.

## Control Flow
Construction and setters normalize code/data addresses through the process to avoid comparing architecture-specific tagged or decorated addresses. Equality first compares CFA without metadata. If both symbol scopes are null, equality falls back to PC comparison; otherwise equality is by exact symbol-scope pointer.

Ordering primarily compares CFA without metadata. If CFAs match and both scopes are non-null, the operator treats a frame whose block is contained by the other frame's block, within the same function, as younger/less. Otherwise it returns false rather than guessing.

## Dependencies
The file depends on `StackID`, `Process`, `Stream`, and symbol interfaces for `Block`, `Symbol`, and `SymbolContextScope`. It uses LLDB address types and formatted output support.

## Integration Points
`StackFrameList` uses `StackID` equality to merge current and previous stack frames and uses ordering through `lower_bound` in `GetFrameWithStackID`. `StackFrame` exposes these IDs to callers that need stable frame identity across lazy frame reconstruction, inline frame expansion, and synthetic frame insertion.

## Risks
Ordering assumes downward-growing stacks when comparing CFA values. The source explicitly notes this is not universally guaranteed and that ABI knowledge would be needed for a general solution. Equality with non-null symbol scopes ignores PC differences and relies on pointer identity, so scope lifetime and uniqueness are important. Metadata-bearing CFAs are preserved separately but comparisons intentionally use CFA without metadata; changing that would affect pointer-authentication or tagged-address targets.

## Test/Build Signals
Build coverage is small but requires Target and Symbol headers. Behavioral tests should compare stack IDs with fixed code/data addresses, null versus non-null symbol scopes, inline block containment, metadata-bearing CFAs, and lookup/merge behavior in `StackFrameList` when equivalent frames are reconstructed.

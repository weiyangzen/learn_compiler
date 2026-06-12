# Research: sources/llvm-project/lldb/include/lldb/Target/StackID.h

## Purpose
`StackID.h` defines the identity object used to compare and order stack frames. A stack ID combines PC, canonical frame address, optional symbol context scope, and metadata-preserving CFA storage to identify frames across stack operations.

## Important APIs/Data Structures
`StackID` stores `m_pc`, `m_cfa`, `m_cfa_with_metadata`, and `m_symbol_scope`. Public APIs include construction from PC/CFA/symbol scope/process, PC and CFA getters, symbol scope getter/setter, `Clear`, `IsValid`, and `Dump`.

Protected `SetPC` and `SetCFA` are available to `StackFrame` and `SyntheticStackFrameList` and accept a `Process *` so address metadata can be fixed or preserved appropriately.

Comparison operators `==`, `!=`, and `<` are declared. The less-than relation documents that `frame_id_1 < frame_id_2` means the first frame is younger than the second.

## Control Flow
Stack frame constructors initialize `StackID` from frame PC/CFA and symbol scope. Later frame-list searches compare IDs to find existing frames, selected frames, or prior-frame matches. `Clear` invalidates both PC/CFA identity and symbol scope.

## Dependencies
The header depends on `AddressRange`, `SymbolContextScope`, `Process`, `Stream`, LLDB address constants, and process address-fixing behavior.

## Integration Points
`StackFrame` owns a `StackID`, and `StackFrameList::GetFrameWithStackID` searches by it. Historical, synthetic, and inline frame handling rely on stable identity. Address metadata integration matters for targets with pointer tagging or address masks.

## Risks
Frame identity is subtle for inline frames, tail-call artificial frames, historical frames without CFA, and targets with address metadata. Incorrect PC/CFA normalization can merge distinct frames or prevent matching the same frame across updates. The ordering semantics are domain-specific and should not be treated as normal numeric address ordering.

## Test/Build Signals
Tests should cover valid/invalid IDs, PC-only and CFA-based identity, symbol-scope differences, metadata-preserving CFA access, address fixing through process, equality/inequality, younger-than ordering, dump output, and frame-list lookup by stack ID.

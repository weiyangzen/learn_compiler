# Research: sources/llvm-project/flang-rt/lib/runtime/internal-unit.cpp

## Purpose
Implements internal I/O units backed by character scalars or character arrays rather than external files.

## Important APIs/Data Structures
Defines `InternalDescriptorUnit<Direction::Input/Output>` constructors and methods: `Emit`, `GetNextInputBytes`, `ViewBytesInRecord`, `AdvanceRecord`, `BlankFill`, `BlankFillOutputRecord`, `BackspaceRecord`, and `InquirePos`.

## Control Flow
Constructors bind a descriptor or raw character buffer as the record source/sink. Output `Emit` copies bytes into the current record and tracks position. Input methods expose available bytes from the current record. Record advancement moves across scalar/array records, output blank-fills remaining positions, and backspace rewinds one record.

## Dependencies
Uses runtime descriptors, I/O error handling, freestanding copy/fill tools, and type traits for direction-specific behavior.

## Integration Points
`io-api.cpp` creates internal list/formatted I/O statement states that own or use these units. Formatted and list-directed editing layers see the same `IoStatementState` interface regardless of internal vs external unit.

## Risks
Bounds handling is critical because internal output writes into caller storage. Character array element length, record advancement, blank padding, and direction-specific constness must remain correct.

## Test/Build Signals
Tests should cover internal READ/WRITE to scalars and arrays, short records, blank padding, end-of-record handling, backspace behavior, and both list-directed and formatted internal I/O.

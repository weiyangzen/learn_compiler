# Research: sources/llvm-project/flang-rt/lib/runtime/io-stmt.cpp

## Purpose
`io-stmt.cpp` implements core I/O statement state behavior for internal, external, child, formatted, list-directed, unformatted, miscellaneous, and inquiry statements. It is the runtime bridge between high-level I/O APIs and unit/connection state.

## Important APIs/Data Structures
- `IoStatementBase`: base virtual-like interface with default no-op or failing behavior for emit, receive, record navigation, inquiry, and position methods.
- `InternalIoStatementState`, `ExternalIoStatementState`, and `ChildIoStatementState`: templated by `Direction` for input/output state.
- `InternalFormattedIoStatementState`, `ExternalFormattedIoStatementState`, and `ChildFormattedIoStatementState`: own format processing state and finish it at statement completion.
- `ListDirectedStatementState`: implements list-directed data edit selection, repeat counts, slash termination, complex real/imaginary handling, and separator behavior.
- `IoStatementState`: variant wrapper that dispatches operations through `common::visit`.
- `OpenStatementState`, `CloseStatementState`, `ExternalMiscIoStatementState`, and inquiry states for OPEN/CLOSE/FLUSH/BACKSPACE/ENDFILE/REWIND/WAIT/INQUIRE.

## Control Flow
Internal and external statement states forward byte movement, record movement, and positioning to their backing internal unit or `ExternalFileUnit`. `CompleteOperation()` is the key lifecycle hook: formatted output finishes the format, list output may advance records, input finalizes or preserves non-advancing state, and external output flushes terminal units.

`IoStatementState` wraps the concrete statement alternatives and forwards all public operations through a variant. Character input supports fast ASCII fields, UTF-8 decoding, internal wide-character input, field-width accounting, padding, EOR/EOF signaling, and list-directed separator detection.

OPEN validates incompatible specifiers, NEWUNIT requirements, scratch/file constraints, access/form changes, and then opens or reopens the unit. INQUIRE states answer keyword hashes for connected units, bad/unconnected units, unconnected files, and IOLENGTH.

## Dependencies
The file depends on `io-stmt.h`, `unit.h`, connection/format/memory/tools/UTF helpers, encoded emit helpers, and standard `<algorithm>`, `<cstdio>`, `<cstring>`, `<limits>`, and `<type_traits>`. It is deeply coupled to `ExternalFileUnit`, `ConnectionState`, `MutableModes`, `IoErrorHandler`, `FormatControl`, and descriptor I/O support.

## Integration Points
I/O API entry points construct these statement states and return cookies to descriptor, formatted, list-directed, NAMELIST, and defined-I/O routines. `namelist.cpp` relies on list-directed state fields such as `eatComma`, `hitSlash`, and namelist group tracking. `pseudo-unit.cpp` has a matching destruction path for pseudo external units.

## Risks
Lifecycle ordering is fragile because `EndIoStatement()` can destroy the statement object or backing unit. Non-advancing I/O state (`leftTabLimit`, `furthestPositionInRecord`, `positionInRecord`) must remain consistent to avoid record corruption. Child I/O is conditionally unsupported under `RT_DEVICE_AVOID_RECURSION`. Inquiry keyword hashes crash on unknown values, so hash/table drift is risky.

## Test/Build Signals
Tests should cover internal/external formatted and list-directed I/O, non-advancing input/output, OPEN specifier validation, CLOSE deletion, FLUSH/BACKSPACE/REWIND/ENDFILE, INQUIRE keyword results, UTF-8 decoding errors, list repeat counts, and child defined I/O. Build signals include template instantiations for both directions and device/offload macro configurations.

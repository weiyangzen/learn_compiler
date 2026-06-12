# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/io-stmt.h

## Purpose

`io-stmt.h` declares the state-machine classes for active Fortran I/O statements. It unifies internal, external, formatted, list-directed, unformatted, child, OPEN/CLOSE/INQUIRE, and miscellaneous statements behind the `IoStatementState` cookie used by the runtime I/O API.

## Important APIs/Data Structures

- `IoStatementState` is a variant of reference wrappers over all concrete statement state types and projects common operations to the active alternative.
- Base types include `IoStatementBase`, `FormattedIoStatementState`, `ListDirectedStatementState`, `InternalIoStatementState`, `ExternalIoStatementBase`, `ExternalIoStatementState`, and `ChildIoStatementState`.
- Concrete states cover internal/external formatted/list/unformatted I/O, child I/O, OPEN, CLOSE, no-unit/noop, INQUIRE variants, IOLENGTH, FLUSH/BACKSPACE/ENDFILE/REWIND/WAIT, and erroneous statements.
- `FastAsciiField` accelerates formatted ASCII input scanning.

## Control Flow

Runtime entry points create a concrete statement state and return its `IoStatementState` cookie. Per-item input/output APIs call methods such as `Emit`, `Receive`, `GetNextDataEdit`, `AdvanceRecord`, and `GetConnectionState`, which dispatch through the variant to the active state. `CompleteOperation` finalizes pending record/file behavior, and `EndIoStatement` returns the final IOSTAT and reclaims statement resources.

## Dependencies

It depends on connection, descriptors, file units, format parsing, internal units, error handling, optional/reference/variant utilities, visit support, freestanding tools, and public I/O API declarations.

## Integration Points

This header is the internal backbone behind `flang/Runtime/io-api.h`. Format parsing, file buffering, defined I/O, namelist/list-directed logic, external file units, and runtime entry points all meet at these statement objects.

## Risks

The variant-based dispatch avoids virtual calls but requires every concrete state to implement the expected surface correctly. Statement completion must be idempotent. Child I/O and namelist/list-directed repetition state have many edge cases. Fast ASCII paths must agree with slow UTF/internal-kind paths.

## Test/Build Signals

Tests should exercise every statement family, repeated `CompleteOperation`, `EndIoStatement` return codes, formatted and list-directed input/output, child I/O, INQUIRE keywords, IOLENGTH byte counting, bad-unit recovery, async WAIT, and fast/slow input path equivalence.

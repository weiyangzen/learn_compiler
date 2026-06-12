# Research: sources/llvm-project/flang-rt/lib/runtime/connection.cpp

## Purpose
Implements saved I/O connection positioning for formatted/runtime I/O operations that need speculative record movement and restoration.

## Important APIs/data structures
Defines `Fortran::runtime::io::SavedPosition`, an RAII helper holding an `IoStatementState &`, a saved `ConnectionState`, and cancellation state. The relevant connection fields are current record number, left tab limit, furthest position, current position, and pinned-frame status.

## Control flow
The constructor snapshots the current connection state and marks the frame pinned. The destructor restores unless cancelled: it backspaces records until the current record number matches the saved one, then restores tab and position fields and the previous pinned-frame flag.

## Dependencies
Includes `connection.h`, `environment.h`, and `io-stmt.h`. It relies on `IoStatementState::GetConnectionState()` and `IoStatementState::BackspaceRecord()`.

## Integration points
Used by I/O parsing and formatting paths that may need to peek ahead or temporarily alter record position, then roll back on failure or alternate interpretation.

## Risks
Destructor behavior performs I/O state mutation; it must not run after the underlying statement state is invalid. Backspacing loops assume record numbers and `BackspaceRecord()` remain consistent. Incorrect cancellation can either lose intended movement or restore when the caller committed it.

## Test/build signals
Tests should exercise speculative reads, rollback across record boundaries, cancellation, and nonadvancing/tab-position interactions. No local build or test was run for this research note.

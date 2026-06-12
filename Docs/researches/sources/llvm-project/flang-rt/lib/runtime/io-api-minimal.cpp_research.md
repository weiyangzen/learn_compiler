# Research: sources/llvm-project/flang-rt/lib/runtime/io-api-minimal.cpp

## Purpose
Implements the minimal subset of the public I/O API needed for common external list-directed output and scalar output operations.

## Important APIs/Data Structures
Defines `BeginExternalListOutput`, scalar `OutputInteger*`, `OutputReal*`, `OutputComplex*`, `OutputAscii`, and `OutputLogical`, plus helper templates for integer and real output. Uses `Cookie`, `IoStatementState`, `DataEdit`, and output editing routines from `edit-output.h`.

## Control Flow
Begin external list output uses the common helper to create an output statement state. Scalar output functions cast the cookie back to `IoStatementState`, then call list-directed output editors or emit raw character bytes. Complex output writes paired real components with list-directed formatting.

## Dependencies
Includes `edit-output.h`, `io-api-common.h`, `unit.h`, format/I/O statement/terminator/tools headers, and public `io-api.h`.

## Integration Points
The full `io-api.cpp` intentionally leaves these APIs here so minimal runtime builds can provide simple printing without all I/O features. GPU server deferred calls also target these public I/O names.

## Risks
Minimal API behavior must remain ABI-compatible with the full public I/O API. Scalar formatting must match full list-directed semantics even though the implementation is smaller.

## Test/Build Signals
Tests should link against minimal runtime configurations and print integer, real, complex, logical, and character values. Link tests should ensure symbols split between `io-api-minimal.cpp` and `io-api.cpp` resolve together.

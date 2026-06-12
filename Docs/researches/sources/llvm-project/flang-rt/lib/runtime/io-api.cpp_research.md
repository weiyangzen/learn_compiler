# Research: sources/llvm-project/flang-rt/lib/runtime/io-api.cpp

## Purpose
Implements the full public Fortran runtime I/O statement API, excluding the minimal scalar output functions split into `io-api-minimal.cpp`.

## Important APIs/Data Structures
Defines begin functions for internal/external, array/scalar, formatted/list-directed, and unformatted I/O. Also implements handler enabling, specifier setters (`SetAdvance`, `SetBlank`, `SetDecimal`, `SetDelim`, `SetPad`, `SetPos`, `SetRec`, `SetRound`, `SetSign`, `SetAccess`, `SetAction`, `SetAsynchronous`, `SetConvert`, `SetEncoding`, `SetForm`, `SetPosition`, `SetRecl`, `SetStatus`, `SetFile`, `GetNewUnit`), descriptor/scalar input/output, inquiry APIs, and unit-number validation.

## Control Flow
Begin routines allocate the appropriate `IoStatementState`, acquire or validate units, set formatted/unformatted direction, and return an opaque `Cookie`. Setter routines parse keyword strings and mutate pending statement state. Data transfer routines dispatch to descriptor I/O or edit input/output routines. End-of-statement paths return `Iostat` and expose messages/lengths.

## Dependencies
Depends on descriptor I/O, edit input/output, common unit helpers, unit state, descriptors, environment, format, memory, terminator/tools, and public I/O API declarations.

## Integration Points
This file is the primary ABI surface used by lowering for Fortran `OPEN`, `CLOSE`, `READ`, `WRITE`, `INQUIRE`, `WAIT`, and related statements. It integrates internal units, external units, format control, descriptor transfer, and error handling.

## Risks
The surface area is large and keyword parsing must match standard spelling and defaults. Cookie lifetime/type correctness is critical. Formatted/unformatted conflicts, child I/O, async IDs, and unit-number range checks are high-risk paths.

## Test/Build Signals
Tests should cover every I/O statement family, keyword setter, internal/external units, formatted/unformatted transfers, descriptors, errors with and without handlers, `IOMSG`, `SIZE`, `IOLENGTH`, `INQUIRE`, and edge unit numbers.

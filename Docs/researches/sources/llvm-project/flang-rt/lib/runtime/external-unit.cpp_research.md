# Research: sources/llvm-project/flang-rt/lib/runtime/external-unit.cpp

## Purpose
Manages Fortran external file units: opening, closing, flushing, crash flushing, predefined units, unit-map locking, and asynchronous operation IDs.

## Important APIs/Data Structures
Defines global unit-map locks and `UnitMap *unitMap`. Implements `FlushOutputOnCrash`, `ExternalFileUnit::OpenUnit`, `OpenAnonymousUnit`, `CloseUnit`, `DestroyClosed`, `CloseAll`, `FlushAll`, `GetAsynchronousId`, and `Wait`.

## Control Flow
Open paths coordinate through locks, resolve or create a unit, set file properties, and delegate low-level descriptor work to `OpenFile`. Close paths end active statements, handle keep/delete status, remove closed units from the map, and free resources. Crash flushing walks active output units to emit pending output before termination.

## Dependencies
Uses `unit-map.h`, `unit.h`, I/O error handling, runtime locks, tools, and C stdio limits. Low-level file operations are supplied by `OpenFile` in `file.cpp`.

## Integration Points
Called by `io-api-common.h` and `io-api.cpp` when I/O statements need an external unit. It is the shared unit registry for formatted, unformatted, extension flush/seek/tell, and close-all runtime behavior.

## Risks
Unit-map lifetime, lock ordering, and destruction during process termination are sensitive. Asynchronous operation IDs and pending states must not be reused incorrectly. Crash flushing must avoid recursive or unsafe I/O.

## Test/Build Signals
Tests should cover opening existing/new/scratch units, anonymous/newunit flows, close keep/delete, flush-all/close-all, predefined stdin/stdout/stderr behavior, and concurrent unit access if supported.

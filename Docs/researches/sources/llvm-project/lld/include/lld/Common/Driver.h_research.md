# Research: sources/llvm-project/lld/include/lld/Common/Driver.h

## Purpose
Declares LLD's generic library entry point and driver flavor dispatch types.

## Important APIs/Data Structures
`Flavor`, `Driver`, `DriverDef`, `Result`, `lldMain`, `LLD_HAS_DRIVER`, and `LLD_ALL_DRIVERS` define how callers expose and invoke linked-in frontend drivers.

## Control Flow
Applications pass argv, streams, and a list of available drivers to `lldMain`; it chooses a driver flavor and returns a process-style code plus re-entry safety information.

## Dependencies
Depends on LLVM `ArrayRef` and raw streams.

## Integration Points
Used by the `lld` executable, library embedders, and frontend declarations such as COFF, ELF, MinGW, Mach-O, and Wasm.

## Risks
The driver table must match actually linked libraries. Incorrect `canRunAgain` handling after crashes can make embedders unsafe.

## Test/Build Signals
LLD unit tests and executable smoke tests validate flavor dispatch and linked-driver declarations.

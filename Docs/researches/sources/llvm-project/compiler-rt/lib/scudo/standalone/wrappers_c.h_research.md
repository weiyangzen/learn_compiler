# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/wrappers_c.h

## Purpose
Declares Scudo mallinfo compatibility structures and the `SCUDO_MALLINFO` type-selection macro used by C wrappers.

## Important APIs/Data Structures
Important data structures are `__scudo_mallinfo`, `__scudo_mallinfo2`, `__scudo_mallinfo_data_t`, and `SCUDO_MALLINFO`.

## Control Flow
The header chooses integer field width based on Android and uses an existing system `mallinfo` declaration when present to avoid return-type conflicts.

## Dependencies
Depends on Scudo platform macros and stats types.

## Integration Points
Consumed by `wrappers_c.cpp` and ABI-facing code that must return mallinfo-compatible data.

## Risks
Field-width differences can truncate values on non-Android `mallinfo`; conflicting system headers are handled only through `STRUCT_MALLINFO_DECLARED`.

## Test/Build Signals
Build signal is successful compilation with and without system malloc headers. Runtime signal is correct stats mapping in wrapper tests.

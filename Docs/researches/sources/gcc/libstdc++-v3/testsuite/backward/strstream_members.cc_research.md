# Research: sources/gcc/libstdc++-v3/testsuite/backward/strstream_members.cc

## Purpose
- Runtime smoke test for basic deprecated `strstream` member behavior, including repeated insertion and buffer ownership via `ostrstream::str()`.

## Important APIs/Data Structures
- Uses `std::strstream`, `std::ostrstream`, manipulators `std::endl` and `std::ends`, and raw `char*` returned by `str()`.

## Control Flow
- `test01` streams integers 0 through 999 into a `strstream` and appends a null terminator via `std::ends`.
- `test02` extracts a heap buffer from `ostrstream::str()` and deletes it.
- `main` runs both smoke tests.

## Dependencies
- Depends on `<strstream>` and `<testsuite_hooks.h>`.
- Compiled with deprecation warnings suppressed.

## Integration Points
- Covers legacy stream buffer growth and ownership conventions still needed for backward compatibility.

## Risks
- No explicit content checks on the produced stream data.
- Correct deletion of the returned buffer is exercised only in the simplest case.

## Test/Build Signals
- Runtime success is the signal; the file uses no `VERIFY` assertions.
- The backward path and deprecation suppression show intentional compatibility maintenance.

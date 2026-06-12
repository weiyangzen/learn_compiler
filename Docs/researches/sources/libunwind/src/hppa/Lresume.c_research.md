# Research: sources/libunwind/src/hppa/Lresume.c

## Purpose
Instantiates the HPPA resume implementation for the local build configuration.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gresume.c`, exposing `unw_resume()` and local resume helpers.

## Control Flow
Runtime behavior is inherited from `Gresume.c`.

## Dependencies
Depends on `libunwind.h` and the included implementation.

## Integration Points
Provides the local library’s execution-resume endpoint for HPPA cursors.

## Risks
All high-risk semantics come from the included resume implementation, which mutates live machine state.

## Test/Build Signals
Indirectly validated by HPPA resume integration tests.

# Research: sources/gcc/libstdc++-v3/config/os/bsd/darwin/ctype_base.h

## Purpose
Defines Darwin-specific `ctype_base` masks using BSD rune/ctype constants.

## Important APIs/Data Structures
- `mask` is `unsigned long`.
- Categories map to Darwin/BSD ctype bits, with `blank` defined explicitly.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on Darwin/BSD ctype macros.

## Integration Points
- Provides the mask ABI for the Darwin configure and inline files.

## Risks
- If Apple changes rune or ctype contracts, classification semantics drift silently.

## Test/Build Signals
- BSD-rune-backed classification tests are the best validation.

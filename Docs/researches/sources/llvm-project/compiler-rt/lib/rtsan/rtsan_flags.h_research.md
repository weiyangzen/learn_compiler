# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_flags.h

## Purpose
Declares RTSan's flag storage type and accessors.

## Important APIs/Data Structures
Defines struct `Flags` by expanding `RTSAN_FLAG` entries from `rtsan_flags.inc`, method `ContainsSuppresionFile`, global `flags_data`, inline `flags()`, and `InitializeFlags()`.

## Control Flow
The header initializes flag fields with defaults at construction via in-class initializers. `ContainsSuppresionFile` checks whether the suppressions string is nonempty.

## Dependencies
Depends on `rtsan_flags.inc` being included with the `RTSAN_FLAG` macro set. It otherwise avoids external includes.

## Integration Points
`rtsan_flags.cpp` owns initialization and parsing. Runtime modules read `flags()` for halt behavior, statistics, suppressions, and duplicate-stack suppression.

## Risks
`ContainsSuppresionFile` is misspelled in the API name, so callers must use the current spelling. The suppressions pointer must be a valid C string before indexing `[0]`. Adding flags changes the ABI/layout for runtime object files that include this header.

## Test/Build Signals
Builds catch malformed `rtsan_flags.inc` expansions. Suppression/statistics behavior depends on the fields declared here.


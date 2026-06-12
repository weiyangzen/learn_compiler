# Research: sources/icecream/daemon/file_util.h

## Purpose
This header declares the daemon’s lightweight path and filesystem utility helpers. It exposes a small, reusable interface without dragging in daemon protocol or logging dependencies.

## Important APIs/Data Structures
The public surface is five functions: `split`, `get_relative_path`, `get_canonicalized_path`, `mkpath`, and `rmpath`. Their signatures show that most helpers are string-based and return values directly, while the destructive removal helper reports success as a boolean.

## Control Flow
The header contains no runtime logic. It simply presents prototypes for the implementations in `file_util.cpp`.

## Dependencies
It includes `<vector>` and `<string>` and nothing Icecream-specific. That keeps it broadly usable across daemon code.

## Integration Points
Any daemon code needing filesystem tree creation or normalized path manipulation can include this header. Its narrow interface makes it a low-friction dependency for environment-management or cache-related tasks.

## Risks
Because the header exposes destructive helpers like `rmpath()` with minimal semantic documentation, misuse is possible if callers assume stronger safety guarantees than the implementation provides. The lack of richer types also means path intent is conveyed only by convention.

## Test/Build Signals
There are no direct test/build hooks in the header. The main structural signal is that these helpers are intentionally separated from heavier daemon headers, which should make them suitable for isolated unit tests if the project chooses to add them.

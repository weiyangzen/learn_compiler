# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stackdepot.h

## Purpose
This header declares the public stack depot API shared across sanitizers. It gives clients a stable way to store, retrieve, and reference-count stack traces by 32-bit id.

## Important APIs/Data Structures
`StackDepotHandle` wraps a node pointer plus id and exposes `valid`, `id`, `use_count`, and `inc_use_count_unsafe`. Global APIs include `StackDepotGetStats`, `StackDepotPut`, `StackDepotPut_WithHandle`, `StackDepotGet`, fork coordination helpers, background-thread shutdown, and `StackDepotTestOnlyUnmap`.

## Control Flow
The header itself does not implement logic, but it defines the lifecycle clients follow: put a `StackTrace`, optionally keep a handle, later retrieve the trace, and coordinate with fork or test teardown when necessary.

## Dependencies
It depends on common sanitizer types and `sanitizer_stacktrace.h`. Actual storage and hashing live in the `.cpp` and base-template files.

## Integration Points
Any sanitizer subsystem that wants compact, deduplicated stack identity uses this interface. `StackDepotHandle` gives code a place to track use counts without exposing the full depot internals.

## Risks
`inc_use_count_unsafe` is named honestly: callers must know the concurrency constraints around use-count updates. The header exposes lifecycle hooks like `StackDepotStopBackgroundThread`, which hints that using the depot safely in tests or process teardown requires extra discipline.

## Test/Build Signals
API-level tests should verify repeated insertions reuse ids and that handles remain usable across normal runtime operations. Fork and teardown paths also deserve explicit coverage because they are part of the public surface.

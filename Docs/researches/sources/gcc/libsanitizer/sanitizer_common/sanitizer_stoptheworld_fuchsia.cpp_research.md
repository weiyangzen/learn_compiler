# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld_fuchsia.cpp

## Purpose
This file implements a minimal Fuchsia stop-the-world path using `__sanitizer_memory_snapshot`. It is intentionally narrow: enough for ASan's needs, but not a full suspended-thread register interface.

## Important APIs/Data Structures
The main API is `StopTheWorld`. A small local `Params` struct packages the user callback and argument across the snapshot callback boundary.

## Control Flow
`StopTheWorld` fills `Params` and calls `__sanitizer_memory_snapshot`, passing a lambda that reconstructs the parameters and invokes the user callback with a temporary `SuspendedThreadsListFuchsia`. The implementation does not populate real thread/register state.

## Dependencies
It depends on Fuchsia sanitizer snapshot APIs and the stub type declared in `sanitizer_stoptheworld_fuchsia.h`. The file also depends on the common stop-the-world callback contract.

## Integration Points
This backend allows common runtime code to compile against `StopTheWorld` on Fuchsia, while making clear that only memory snapshot semantics are really available. The callback surface remains compatible with the shared header.

## Risks
The comment explicitly says there is no real suspended-thread list, so code expecting register enumeration or LSan-style thread inspection cannot rely on this backend. The implementation is therefore compatible at the API level but intentionally incomplete semantically.

## Test/Build Signals
It builds only for `SANITIZER_FUCHSIA`. Runtime validation is mostly that ASan use cases complete without crashing and that callback invocation occurs within the snapshot API.

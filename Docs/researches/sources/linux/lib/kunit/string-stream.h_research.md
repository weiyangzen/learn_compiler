# Research: sources/linux/lib/kunit/string-stream.h

## Purpose
This internal KUnit header declares the string-stream data structures and helper functions used by KUnit message-building code and tests.

## Important APIs/Data Structures
- `struct string_stream_fragment` contains a `list_head` and fragment buffer pointer.
- `struct string_stream` contains fragment list, spinlock, GFP flags, total length, and `append_newlines` policy.
- Declarations cover allocation/free, add/vadd, get/clear/append, emptiness, destroy, and KUnit-managed variants.
- `string_stream_set_append_newlines()` is the inline setter for newline policy.

## Control Flow
- The header has no runtime flow; it defines the shared contract used by implementation and callers.
- Callers allocate a stream, append fragments, optionally obtain a concatenated string, then clear or destroy it.
- The inline setter changes only a policy flag that `string_stream_vadd()` consumes later.

## Dependencies
- Includes Linux spinlock, types, and stdarg headers.
- Forward-declares `struct kunit` so managed APIs can be declared without pulling full KUnit internals into every consumer.

## Integration Points
- Shared between `string-stream.c`, `string-stream-test.c`, and KUnit core code that records logs or assertion messages.
- Encodes the concurrency contract through the exposed lock/list fields, although normal callers should use functions rather than manipulating internals.

## Risks
- Because the structures are visible internally, direct field access can bypass length or lock invariants.
- The header is not a stable external ABI, but changes require coordinated updates to KUnit implementation and tests.
- The append-newline flag affects formatting semantics globally for a stream.

## Test/Build Signals
- Build signal: all KUnit files including this header compile with consistent structure definitions.
- Runtime signal: tests using managed/unmanaged stream allocation observe correct length, contents, and cleanup.

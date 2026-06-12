# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_history.h

## Purpose
This header exposes the thread-history rendering helper for clients that already maintain a `ThreadRegistry`.

## Important APIs/Data Structures
- `PrintThreadHistory(ThreadRegistry& registry, InternalScopedString& out)`

## Control Flow
- The file is declarative only; it provides the single public entry point implemented in the matching `.cpp`.

## Dependencies
- Includes `sanitizer_thread_registry.h` so callers can pass the registry type directly.

## Integration Points
- Used by reporting or debugging code that wants a textual summary of thread ancestry without depending on the implementation details of `ThreadRegistry`.

## Risks
- The header itself has little risk; the main concern is that callers must provide a valid, populated `ThreadRegistry` and output buffer.

## Test/Build Signals
- Build success and linkage against `PrintThreadHistory` are the primary signals for this header.
- The sparse API surface suggests testing belongs at the `.cpp` behavior level rather than here.

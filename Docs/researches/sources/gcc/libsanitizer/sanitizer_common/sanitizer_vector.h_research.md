# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_vector.h

## Purpose
Defines a minimal internal vector container for sanitizer runtimes, avoiding STL dependencies while still supporting dynamic growth and indexed storage.

## Important APIs/Data Structures
- `template <typename T> class Vector`
- Core methods: `Reset`, `Size`, `operator[]`, `PushBack`, `PopBack`, `Resize`
- Internal storage pointers: `begin_`, `end_`, `last_`
- `EnsureSize(...)`: growth and reallocation logic

## Control Flow
The vector starts empty, lazily allocates on first growth, and expands capacity by 25% with a minimum initial capacity of 16. `PushBack` and `Resize` call `EnsureSize`, which may allocate a new buffer, copy existing bytes, and free the old one. New elements are zero-initialized instead of constructed through full C++ container semantics.

## Dependencies
Depends on sanitizer internal allocator APIs and internal libc helpers (`InternalAlloc`, `InternalFree`, `internal_memcpy`, `internal_memset`).

## Integration Points
Serves as a low-overhead container for sanitizer runtime code where STL is unavailable or undesirable. It is suitable for POD-like storage and runtime-internal bookkeeping.

## Risks
This is a raw byte-copying container, not a general C++ object container: it does not run constructors/destructors for elements and assumes memcpy-safe semantics. Using it with non-trivially copyable or ownership-heavy types would be unsafe.

## Test/Build Signals
As a header-only helper, its quality signal is successful use by sanitizer components. Reallocation, zero-fill, and bounds assumptions are likely covered indirectly by runtime tests that exercise internal vectors.

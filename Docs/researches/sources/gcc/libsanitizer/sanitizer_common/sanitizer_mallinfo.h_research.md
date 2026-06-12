# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_mallinfo.h

## Purpose
This header defines platform-specific sanitizer-owned stand-ins for `mallinfo`-style structs so runtime code can refer to allocator statistics layouts without depending directly on libc declarations that vary by platform and width.

## Important APIs/data structures
- `__sanitizer_struct_mallinfo`
- `__sanitizer_struct_mallinfo2`
- Platform branches:
  - Android: ten `uptr` fields
  - Linux/Apple/Fuchsia: classic `mallinfo` uses ten `int` fields and `mallinfo2` uses ten `uptr` fields

## Control flow
- Compile-time platform selection chooses which struct definitions exist.
- There is no runtime logic; the file is a layout contract only.

## Dependencies
- `sanitizer_internal_defs.h` for `uptr`
- `sanitizer_platform.h` for `SANITIZER_ANDROID`, `SANITIZER_LINUX`, `SANITIZER_APPLE`, `SANITIZER_FUCHSIA`

## Integration points
- Any sanitizer code that needs to declare or copy `mallinfo`/`mallinfo2`-compatible data without including system headers can use these types.
- The separate `mallinfo` and `mallinfo2` forms allow code to distinguish legacy `int`-sized accounting from widened `size_t`-style accounting.

## Risks
- The structs intentionally hide field names and expose only raw arrays, so users must know the external ABI ordering elsewhere.
- If libc changes the underlying layouts on supported targets, these stand-ins would silently drift.

## Test/build signals
- Header-only and compile-time-only; correct platform selection is the main build signal.
- Consumers that marshal allocator statistics are the practical runtime verification path.

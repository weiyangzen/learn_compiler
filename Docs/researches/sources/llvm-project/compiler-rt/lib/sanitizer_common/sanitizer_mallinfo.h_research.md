# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_mallinfo.h

## Purpose
`sanitizer_mallinfo.h` defines sanitizer-owned stand-ins for platform `mallinfo` and `mallinfo2` result structures. It avoids depending directly on libc allocator headers while preserving ABI-shaped storage.

## Important APIs/Data Structures
- On Android, `__sanitizer_struct_mallinfo` stores ten `uptr` values.
- On Linux, Apple, and Fuchsia, `__sanitizer_struct_mallinfo` stores ten `int` values.
- On Linux, Apple, and Fuchsia, `__sanitizer_struct_mallinfo2` stores ten `uptr` values.

## Control Flow
The header uses preprocessor platform guards to choose the struct field width. There are no functions or runtime branches.

## Dependencies
It includes `sanitizer_internal_defs.h` for `uptr` and `sanitizer_platform.h` for platform macros.

## Integration Points
Allocator interceptors and public sanitizer allocation APIs can use these structures to return mallinfo-compatible data without including system-specific allocator definitions. The array layout gives callers stable storage while individual fields are interpreted by the relevant wrapper code.

## Risks
The structs intentionally encode ABI assumptions. If a platform changes `mallinfo` layout or if a new platform is added without updating this header, interceptors may return incorrectly sized data. The anonymous array representation hides field names, making field-order mistakes possible in users.

## Test/Build Signals
Build signals are platform-guarded compiler-rt builds on Android, Linux, Apple, and Fuchsia. ABI tests should check `sizeof` and field width against intercepted `mallinfo`/`mallinfo2` expectations for each supported platform.

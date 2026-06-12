# Research: sources/gcc/libsanitizer/hwasan/hwasan_poisoning.h

## Purpose
This header declares the two main tag-writing helpers used throughout the runtime: a byte-range wrapper and a platform-specific aligned primitive.

## Important APIs/Data Structures
It declares `uptr TagMemory(uptr p, uptr size, tag_t tag)` and `uptr TagMemoryAligned(uptr p, uptr size, tag_t tag)` in `namespace __hwasan`.

## Control Flow
The header contains no implementation. The expected split is that `TagMemory` handles generic rounding semantics and `TagMemoryAligned` is supplied by platform files such as `hwasan_linux.cpp` or `hwasan_fuchsia.cpp`.

## Dependencies
It depends on `hwasan.h` for `uptr` and `tag_t`.

## Integration Points
Allocator code, global tagging, DSO unload handling, and exception unwinding all call these declarations. The platform files provide the actual aligned implementation.

## Risks
The declarations are small but central. Any signature drift would break multiple subsystems, and the aligned-vs-unaligned contract needs to remain clear to callers.

## Test/Build Signals
Successful linkage between generic callers and platform implementations is the main signal. The dual-function split is itself a design signal that alignment behavior matters.

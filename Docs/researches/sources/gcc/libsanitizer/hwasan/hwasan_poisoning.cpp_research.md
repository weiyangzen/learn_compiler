# Research: sources/gcc/libsanitizer/hwasan/hwasan_poisoning.cpp

## Purpose
This file provides a small cross-platform helper for tagging an arbitrary byte range by rounding it to shadow granule boundaries, and it contains the current LeakSanitizer poison-query stub for HWASan heaps.

## Important APIs/Data Structures
The main function is `uptr TagMemory(uptr p, uptr size, tag_t tag)`, which expands to aligned shadow writes through `TagMemoryAligned`. In the LSan namespace, it also defines `bool WordIsPoisoned(uptr addr)`.

## Control Flow
`TagMemory` rounds the start down and the end up to `kShadowAlignment`, then delegates to the platform-specific `TagMemoryAligned` implementation. `WordIsPoisoned` currently returns `false` unconditionally and carries a FIXME noting that true tag checking is not implemented there yet.

## Dependencies
It depends on `hwasan_poisoning.h`, `hwasan_mapping.h`, `interception/interception.h`, and Linux/common sanitizer helpers.

## Integration Points
General runtime code, exception unwinding, and DSO unload handling use `TagMemory` when they need a byte-range API instead of the aligned primitive. LSan queries `WordIsPoisoned`, though this implementation is currently only a placeholder.

## Risks
The LSan stub is the main risk: consumers might assume real poison-state knowledge that this file does not provide. The rounding behavior in `TagMemory` also means callers must expect granule-based rather than byte-precise shadow effects.

## Test/Build Signals
The file is small, so the strongest signal is the explicit FIXME in `WordIsPoisoned`. Correct integration depends on callers understanding that `TagMemoryAligned` is the real platform primitive.

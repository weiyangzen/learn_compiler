# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_poisoning.cpp

## Purpose
This file implements generic HWASan memory tagging over arbitrary address ranges and provides a placeholder LSan poisoning query.

## Important APIs/Data Structures
The primary function is `__hwasan::TagMemory(uptr p, uptr size, tag_t tag)`. It rounds the range to shadow granule alignment and delegates to platform-specific `TagMemoryAligned`. It also defines `__lsan::WordIsPoisoned`.

## Control Flow
`TagMemory` rounds start down and end up to `kShadowAlignment`, computes the aligned size, and calls `TagMemoryAligned`. `WordIsPoisoned` currently always returns false.

## Dependencies
It depends on `hwasan_poisoning.h`, mapping constants, interception headers, sanitizer common utilities, and sanitizer Linux declarations.

## Integration Points
Stack cleanup, global tagging, allocator tagging, longjmp/vfork handling, and module unload paths call `TagMemory`. LSan links against `WordIsPoisoned` through sanitizer interfaces.

## Risks
Rounding means callers that need short-granule precision must handle it separately. `WordIsPoisoned` is marked as a FIXME-style stub, so LSan does not use HWASan tag state for word poisoning here.

## Test/Build Signals
Tests that validate stack/global/heap tag clearing indirectly exercise `TagMemory`. Build success confirms LSan symbol availability.

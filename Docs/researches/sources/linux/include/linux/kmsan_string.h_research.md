# Research: sources/linux/include/linux/kmsan_string.h

## Purpose
This header centralizes prototypes for KMSAN-provided memory/string primitives that replace or wrap default kernel implementations when sanitizer instrumentation is active.

## Important APIs/Data Structures
It declares `__msan_memcpy()`, `__msan_memset()`, and `__msan_memmove()`. These functions mirror standard memory primitive signatures while preserving or updating KMSAN metadata.

## Control Flow
Headers or code paths that need sanitizer-aware memory operations include this file and call the declared `__msan_*` routines instead of open-coding prototypes. Implementations are supplied by KMSAN runtime code.

## Dependencies
It requires `size_t` visibility from surrounding includes or standard kernel type headers included before use.

## Integration Points
The declarations connect low-level string/memory operation overrides with KMSAN runtime metadata propagation.

## Risks
Prototype drift from implementation would break sanitizer builds. Calling these functions without KMSAN runtime support would be a link/build error unless guarded by configuration.

## Test/Build Signals
KMSAN builds should link these symbols and verify metadata propagation for memcpy, memset, and memmove. Non-KMSAN paths should not require these symbols unless intentionally provided.

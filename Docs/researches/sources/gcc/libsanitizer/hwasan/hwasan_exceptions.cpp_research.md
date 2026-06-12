# Research: sources/gcc/libsanitizer/hwasan/hwasan_exceptions.cpp

## Purpose
This file provides the HWASan exception-unwinding personality wrapper that clears stack tags while unwinding through instrumented frames, preventing stale tags from poisoning later stack reuse.

## Important APIs/Data Structures
The main exported API is `__hwasan_personality_wrapper`. Supporting typedefs model the real unwinder callback (`PersonalityFn`) plus opaque accessors `GetGRFn` and `GetCFAFn` used to safely read registers and CFA from potentially different unwinder implementations.

## Control Flow
The wrapper first delegates to the real personality routine when present. During cleanup-phase unwinding with `_URC_CONTINUE_UNWIND`, it extracts frame pointer and CFA from architecture-specific registers, computes the frame span, and calls `TagMemory(UntagAddr(sp), UntagAddr(fp) - UntagAddr(sp), GetTagFromPointer(sp))` to untag the affected stack region. Landing-pad frames are deliberately excluded because resumed exceptions are expected to manage retagging themselves.

## Dependencies
It depends on `hwasan_poisoning.h`, `sanitizer_common`, and the system unwinder API in `<unwind.h>`.

## Integration Points
Compiler-generated exception support can route through this wrapper so stack cleanup remains HWASan-aware. It complements the normal access-checking runtime by keeping unwound frames from producing false positives later.

## Risks
This code depends on architectural calling-convention assumptions, especially the statement that the frame record appears after locals in instrumented functions. If that assumption stops holding, the untagged region could be too small or too large.

## Test/Build Signals
Signals include the architecture-specific register selection (`rbp`, `x29`, `x8`) and the cleanup-phase gate. Any exception-heavy HWASan runtime tests effectively exercise this logic.

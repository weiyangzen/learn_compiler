# Research: sources/gcc/libsanitizer/asan/asan_poisoning.h

## Purpose
Declares ASan’s shadow-poisoning API and provides fast inline implementations for the hottest shadow-update paths. It is the shared contract between runtime components that need to poison/unpoison application memory and the implementation in `asan_poisoning.cpp`.

## Important APIs/data structures
- `struct PoisonRecord { u32 stack_id; u32 thread_id; uptr begin; uptr end; }`
- Poison history management: `AddPoisonRecord`, `FindPoisonRecord`, `AcquirePoisonRecords`, `ReleasePoisonRecords`.
- Global poisoning control: `SetCanPoisonMemory`, `CanPoisonMemory`.
- Shadow update APIs: `PoisonShadow`, `PoisonShadowPartialRightRedzone`.
- Fast inline helpers: `FastPoisonShadow`, `FastPoisonShadowPartialRightRedzone`.
- `FlushUnneededASanShadowMemory`.

## Control flow
Callers usually invoke the declared wrappers, but the header’s inline fast paths do the actual hot writes. `FastPoisonShadow` either calls Fuchsia shadow-fill support, `memset`s shadow directly, or on non-Windows zeroing paths may reserve shadow memory ranges instead of touching every page. `FastPoisonShadowPartialRightRedzone` computes per-granule shadow values for partially addressable right redzones, honoring `flags()->poison_partial`.

## Dependencies
- ASan interceptors/internal/mapping headers.
- `sanitizer_common` flags and platform abstractions.
- Real `memset` symbol access via interceptor declarations.

## Integration points
- Included by allocator, interceptor, stack, and runtime initialization code that needs low-overhead shadow writes.
- Bridges platform-specific shadow zeroing semantics, especially Fuchsia and Windows differences.

## Risks
- The fast helpers assume proper alignment and are explicitly marked as performance-critical; misuse can corrupt shadow memory silently.
- Zeroing-via-page-reservation behavior depends on platform memory semantics, with a comment noting Windows incompatibility.

## Test/build signals
- Compile-time platform branching across Fuchsia, Windows, and generic POSIX is a major build signal.
- Correctness is indirectly validated by virtually every ASan memory error test because all of them depend on accurate shadow state.

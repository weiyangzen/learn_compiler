# Research: sources/llvm-project/compiler-rt/lib/asan/asan_poisoning.h

## Purpose
Declares ASan's private shadow poisoning interface and defines fast inline helpers for performance-critical shadow updates.

## Important APIs/Data Structures
`PoisonRecord` records stack id, thread id, and poisoned address range. Public declarations include poison-history operations, `SetCanPoisonMemory`, `CanPoisonMemory`, `PoisonShadow`, `PoisonShadowPartialRightRedzone`, and `FlushUnneededASanShadowMemory`. Inline helpers are `FastPoisonShadow` and `FastPoisonShadowPartialRightRedzone`.

## Control Flow
The fast path maps application addresses to shadow addresses and either fills shadow bytes directly, releases zeroed shadow pages back to the OS, or delegates to Fuchsia's `__sanitizer_fill_shadow`. Partial-right-redzone poisoning iterates granule by granule and stores either fully addressable, fully poisoned, or partially addressable shadow values depending on `flags()->poison_partial`.

## Dependencies
Uses `asan_interceptors.h` for `REAL(memset)`, `asan_mapping.h` for address-to-shadow mapping, `asan_internal.h`, sanitizer flags, and platform gates.

## Integration Points
The allocator, stack code, platform code, and poisoning implementation use these helpers to keep shadow updates cheap and consistent.

## Risks
Callers of `FastPoisonShadow` must pass aligned ranges; misuse can corrupt unrelated shadow bytes. The Windows path intentionally avoids the page-release optimization because shadow page states differ there.

## Test/Build Signals
Build coverage should include Fuchsia, Windows, and non-Windows paths. Tests should validate partial redzone bytes with `poison_partial` enabled and disabled, and page-release behavior when zeroing large shadow ranges.

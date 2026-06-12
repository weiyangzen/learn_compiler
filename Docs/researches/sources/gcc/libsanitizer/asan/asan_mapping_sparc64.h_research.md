# Research: sources/gcc/libsanitizer/asan/asan_mapping_sparc64.h

## Purpose
Overrides the generic ASan shadow mapping formulas for 64-bit SPARC, whose 52-bit virtual address layout splits usable memory into low and high halves that are not directly contiguous under the generic linear mapping.

## Important APIs/data structures
- SPARC-specific constants: `VMA_BITS`, `HIGH_BITS`, `kLowMem*`, `kHighMem*`, `kShadowGap*`.
- Specialized translators: `MEM_TO_SHADOW(mem)` and `ShadowToMemSparc64(uptr p)`.
- Region predicates: `AddrIsInLowMem`, `AddrIsInHighMem`, `AddrIsInLowShadow`, `AddrIsInHighShadow`, `AddrIsInShadowGap`.
- Compile-time `static_assert` checks validating round-trips through the mapping.

## Control flow
The mapping strips the high non-VMA bits before applying ASan’s usual shadow scaling, effectively making the low and high SPARC memory halves contiguous for shadow purposes. Shadow-to-memory conversion reverses that process and re-sign-extends into the high range when needed. All address classification helpers then use the SPARC-specific bounds instead of the generic low/mid/high formulas.

## Dependencies
- Included only from `asan_mapping.h` for 64-bit SPARC builds.
- Uses `ASAN_SHADOW_SCALE`, `ASAN_SHADOW_OFFSET`, `PROFILE_ASAN_MAPPING`, and `uptr` supplied by the surrounding header context.

## Integration points
- Drops into the same API surface expected by generic ASan code, so callers elsewhere remain unaware of the platform specialization.
- Necessary for `MemToShadow`/`AddressIsPoisoned` correctness on SPARC64 targets.

## Risks
- The mapping is tuned to SPARC-T4-and-later 52-bit VM assumptions; architectural or kernel-layout differences could invalidate it.
- Because there is no mid-memory region here, generic code that implicitly expects one must rely on the zero-valued stubs remaining correct.

## Test/build signals
- The compile-time `static_assert` mapping round-trips are the strongest immediate correctness signal in this file.
- Successful runtime sanitizer behavior on SPARC64 is the broader integration signal.

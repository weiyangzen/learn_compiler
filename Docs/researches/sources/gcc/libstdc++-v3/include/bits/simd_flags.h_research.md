# Research: sources/gcc/libstdc++-v3/include/bits/simd_flags.h

## Purpose
`simd_flags.h` defines the flag vocabulary used by `<simd>` load and store operations. It models alignment promises, explicit conversion opt-ins, and partial-load/store permissions as compile-time tag sets that can be composed and inspected by later APIs.

## Important APIs/data structures
- `template<typename _Tp, typename _Up = typename _Tp::value_type> struct alignment` and `alignment_v` expose the alignment of a `basic_vec`.
- `_LoadStoreTag` is the common base used to identify valid load/store flags.
- Concrete flags are:
  `__convert_flag`,
  `__aligned_flag`,
  `template<size_t _Np> __overaligned_flag`,
  `__partial_loadstore_flag`.
- `template<typename... _Flags> struct flags` is the composition container for tag sets.
- Public constants are:
  `flag_default`,
  `flag_convert`,
  `flag_aligned`,
  `flag_overaligned<_Np>`,
  and the internal `__allow_partial_loadstore`.

## Control flow
- `alignment<basic_vec<...>>` computes vector alignment from `alignof(basic_vec<...>)`; scalar fallback and other specializations are left to the primary template.
- `__aligned_flag::_S_adjust_pointer` and `__overaligned_flag::_S_adjust_pointer` transform a raw pointer using `assume_aligned`, allowing later load/store code to tell the compiler about alignment guarantees.
- `flags<_Flags...>::operator|` merges two flag packs at compile time and removes duplicates recursively.
- `flags<_Flags...>::_S_test(flags<_F0>)` is a compile-time membership query used by load/store code to branch on the presence of a specific flag.
- `flags<_Flags...>::_S_adjust_pointer` iterates over the stored flag types and applies any available `_S_adjust_pointer` hooks in order.

## Dependencies
- Includes `simd_details.h` and `<bits/align.h>`.
- Requires C++26 mode.
- Uses concepts and type traits defined in `simd_details.h`, especially `__vectorizable` and the eventual `basic_vec` declarations.

## Integration points
- `simd_loadstore.h` is the main consumer. It uses:
  `flag_convert` to permit non-value-preserving conversions,
  `flag_aligned` / `flag_overaligned` to adjust pointers before vector loads or stores,
  `__allow_partial_loadstore` to let unchecked operations behave like partial operations.
- The flag system is intentionally generic enough for compile-time composition, so overloads can accept a single `flags<_Flags...>` parameter instead of a combinatorial set of tag overloads.

## Risks
- Pointer adjustment relies on caller honesty. Passing `flag_aligned` or `flag_overaligned` with a misaligned pointer yields undefined behavior through `assume_aligned`.
- The flags system is compile-time only; invalid semantic combinations are mostly prevented by later consumers rather than by this header itself.
- `flag_convert` relaxes the value-preserving contract, so downstream APIs must apply it consistently to avoid silent narrowing surprises.

## Test/build signals
- Tests should verify flag composition, deduplication, and membership checks at compile time.
- Load/store tests need to confirm that `flag_convert` is required for narrowing conversions and that partial operations are enabled only when the partial flag is present.
- Alignment-related tests are more about optimizer/codegen assumptions and sanitizer behavior than direct runtime output.

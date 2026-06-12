# Research: sources/gcc/libstdc++-v3/include/bits/simd_loadstore.h

## Purpose
`simd_loadstore.h` implements the `<simd>` load and store surface for contiguous ranges and iterators. It provides unchecked and partial vector loads/stores, optional masking, and flag-controlled alignment and conversion behavior.

## Important APIs/data structures
- `__vec_load_return` / `__vec_load_return_t` select the result type: either the explicit vector type `_Vp` or `basic_vec<_Tp>` when `_Vp = void`.
- `__load_mask_type_t` maps a load result type to its corresponding mask type.
- `__sized_contiguous_range` constrains range overloads to contiguous, sized inputs.
- Public APIs are:
  `unchecked_load`,
  `partial_load`,
  `unchecked_store`,
  `partial_store`,
  each with overloads for ranges, iterator-plus-count, iterator-plus-sentinel, and optional masks.

## Control flow
- `unchecked_load` first computes the destination vector type, validates conversion rules with `__loadstore_convertible_to`, determines whether partial behavior is allowed by testing `__allow_partial_loadstore`, and adjusts the source pointer via the supplied flags.
- For statically-sized ranges without partial behavior, it uses `static_assert` to reject undersized sources at compile time. Otherwise it applies `__glibcxx_simd_precondition` runtime checks.
- In `consteval` contexts, loads are synthesized lane-by-lane from the input range. In runtime code, full loads call the vector load constructor `_LoadCtorTag()` or masked/partial helpers such as `_S_partial_load` and `_S_masked_load`.
- Masked loads zero-fill lanes that are either masked off or outside the available partial range.
- `partial_load` is just `unchecked_load` with `__allow_partial_loadstore` ORed into the flag pack.
- `unchecked_store` mirrors the same structure in reverse: validate writability and conversion, adjust the destination pointer, enforce range size unless partial behavior is allowed, then either emit element-by-element `consteval` writes or call `_M_store`, `_S_partial_store`, or `_S_masked_store`.
- `partial_store` wraps `unchecked_store` with the partial flag enabled.

## Dependencies
- Includes `"simd_vec.h"` and relies on types and concepts from `simd_details.h` and `simd_flags.h` through that include chain.
- Enabled only in C++26 mode.
- Uses ranges, spans, contiguous iterators, masks, and internal vector operations such as `_LoadCtorTag`, `_S_partial_load`, `_S_masked_load`, `_M_store`, `_S_partial_store`, and `_S_masked_store`.

## Integration points
- This header is the operational consumer of the conversion and flag system defined in `simd_details.h` and `simd_flags.h`.
- It is the main bridge between ordinary contiguous memory/ranges and `basic_vec` values.
- The actual hardware-specific load/store behavior remains in `basic_vec` implementations, while this header normalizes overloads, constraints, and preconditions.

## Risks
- Alignment flags can make misaligned user pointers undefined if callers over-promise.
- The distinction between unchecked and partial operations is important: unchecked operations require sufficient range size unless the partial flag is added.
- Conversion behavior is intentionally strict. Without `flag_convert`, narrowing or non-value-preserving loads/stores should fail to compile.
- The file has duplicated logic across masked/unmasked and range/iterator overloads; subtle divergence would show up as inconsistent behavior between overload families.

## Test/build signals
- Tests should cover:
  full-size loads/stores,
  undersized range rejection,
  partial zero-fill and masked behavior,
  iterator-based and range-based overload equivalence,
  conversion gating with and without `flag_convert`,
  and compile-time `consteval` execution paths.
- Since runtime fast paths dispatch into vector internals, both semantic tests and target-specific codegen/performance tests are relevant.
- The precondition messages explicitly suggest `partial_load` / `partial_store`, so diagnostic-focused tests can confirm the intended failure mode.

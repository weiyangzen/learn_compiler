# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd.h

## Purpose

This header is the public-facing C++17 experimental SIMD interface for libstdc++. It exposes `std::experimental::parallelism_v2` vector and mask types, ABI selection tags, masked operations, reductions, and convenience algorithms while delegating most architecture-specific mechanics to implementation types declared in companion headers. The file serves as the contract layer between user code and backend SIMD implementations for scalar, fixed-size, x86, NEON, SVE, and related targets (`sources/gcc/libstdc++-v3/include/experimental/bits/simd.h:28-31`, `:105-170`, `:5432-5743`).

## Important APIs/Data Structures

### ABI and trait surface

- `namespace simd_abi` declares ABI tags such as `scalar`, `fixed_size<N>`, `_VecBuiltin`, `_VecBltnBtmsk`, and `_SveAbi`, plus aliases like `native<T>` and `deduce_t<T, N>` that choose the register layout for a type and lane count (`simd.h:105-170`, `:3086-3202`).
- `simd_size<T, Abi>` and `simd_size_v` compute lane counts from ABI tags (`simd.h:3122-3133`).
- `rebind_simd_t<T, V>` and `resize_simd_t<N, V>` let callers keep ABI shape while changing element type or lane count (`simd.h:3152-3190`).
- Alignment flag types `element_aligned_tag`, `vector_aligned_tag`, and `overaligned_tag<N>` encode load/store preconditions and feed alignment assumptions into backend load/store intrinsics (`simd.h:188-220`).

### Core vector type

- `simd<T, Abi>` is the main value vector class. It stores backend member data in `_M_data`, exposes `value_type`, `mask_type`, `abi_type`, and `reference`, and inherits integer-only bitwise/shift operators from `_SimdIntOperators` when the element type is integral (`simd.h:5276-5426`, `:5432-5702`).
- Key constructors include:
  - broadcast from a scalar value (`simd.h:5464-5471`)
  - conversion from fixed-size vectors and optional `static_simd_cast` paths (`simd.h:5473-5494`)
  - generator constructor using an index callback (`simd.h:5496-5502`)
  - load constructor from memory plus alignment flag (`simd.h:5504-5510`)
- Key member APIs include:
  - `copy_from` / `copy_to` for explicit loads and stores (`simd.h:5512-5528`)
  - lane access via `operator[]` (`simd.h:5530-5545`)
  - arithmetic and comparison operators mapped to backend `_SimdImpl` entry points (`simd.h:5595-5659`)

### Core mask type

- `simd_mask<T, Abi>` models per-lane booleans and stores representation in `_M_data`, with a backend-selected mask member type and a normalized integer tag type `_Ip` for load/store conversions (`simd.h:4778-4797`).
- It provides broadcast, bitset conversion helpers, optional cross-mask conversions, masked load, load/store, lane access, logical/bitwise operators, and equality/inequality (`simd.h:4826-4994`).
- Reduction-style mask queries `all_of`, `any_of`, `none_of`, `some_of`, `popcount`, `find_first_set`, and `find_last_set` expose common mask introspection APIs with constexpr fallbacks and backend fast paths (`simd.h:5126-5271`).

### Masked operation wrappers

- `const_where_expression<M, T>` and `where_expression<M, T>` implement masked reads, writes, compound assignment, and masked load/store for both SIMD and scalar-bool cases (`simd.h:3514-3822`).
- Free `where(...)` overloads build those wrappers for `simd`, `simd_mask`, or exact bools and explicitly delete accidental `bool` to `simd` overloads to avoid implicit scalar masking mistakes (`simd.h:3789-3830`).

### Algorithms and casting

- `static_simd_cast` and proposed `simd_bit_cast` provide typed and bitwise conversions between vector or mask representations, selecting fixed-size fallback vectors when ABI-preserving conversion is unsafe or impossible (`simd.h:3203-3338`).
- `reduce`, `hmin`, `hmax`, `min`, `max`, `minmax`, and `clamp` expose common lane-wise and horizontal algorithms on top of ABI-specific `_S_reduce`, `_S_min`, `_S_max`, and `_S_minmax` hooks (`simd.h:3915-4042`).

## Control Flow

The file follows a layered control model rather than a single runtime path:

1. Compile-time feature gating chooses available architectures and register families using preprocessor checks and constexpr feature flags such as `__have_sse`, `__have_neon`, and `__have_sve` (`simd.h:44-56`, `:227-356`).
2. ABI deduction and trait selection map element types and requested widths to an ABI tag, then to `_SimdTraits<T, Abi>`, `_SimdImpl`, and `_MaskImpl` backend types (`simd.h:2975-3202`, `:4740-4777`).
3. Public `simd` / `simd_mask` operations dispatch almost immediately into backend static functions like `_S_load`, `_S_store`, `_S_plus`, `_S_less`, `_S_masked_assign`, `_S_reduce`, `_S_all_of`, and `_S_find_first_set` (`simd.h:3657-3725`, `:3916-4042`, `:4867-4893`, `:5127-5242`, `:5512-5683`).
4. When constant evaluation or obvious constant propagation is possible, several mask reductions bypass backend intrinsics and execute simple loops/folds directly in the header. Otherwise they defer to `_MaskImpl` (`simd.h:5127-5242`).
5. Masked operations flow through `where_expression`, which holds references to both mask and target object, then applies masked assignment/load/store by calling `_Impl::_S_masked_*` helpers with raw internal data extracted via `__data(...)` friends (`simd.h:3514-3726`, `:5661-5669`).

## Dependencies

- Direct local dependencies:
  - `simd_detail.h`: defines most ABI internals, trait bases, backend implementations, and low-level helper types that this header relies on but does not fully implement (`simd.h:30`, comment at `:2975`).
  - `numeric_traits.h`: supplies numeric constants and helper traits used by reductions and floating-point identity element selection (`simd.h:31`, `:3975-4003`).
- Standard library dependencies:
  - `<bit>` and `<bitset>` for alignment math and mask/bitset interop (`simd.h:32-33`, `:200-220`, `:4826-4837`)
  - `<functional>` for default operators such as `plus`, `multiplies`, `bit_and`, and `negate` (`simd.h:39`, `:3548-3553`, `:3916-3958`)
  - `<algorithm>` for `std::min`, `std::max`, and related helper logic (`simd.h:42`, `:292-315`, `:4013-4042`, `:5209-5237`)
- Architecture headers:
  - `x86intrin.h`, `arm_neon.h`, and `arm_sve.h` are included conditionally and indicate that backend implementations may bind directly to vendor intrinsics (`simd.h:44-56`).

## Integration Points

- User code includes this header to obtain the experimental SIMD TS API while remaining mostly insulated from target-specific register formats.
- Backend integration is explicit through `_SimdTraits<T, Abi>`, `_SimdImpl`, and `_MaskImpl`; those implementation classes are the real execution engine, while this file provides overload sets, type plumbing, and API-level validation (`simd.h:4740-4777`, `:4791-4797`, `:5445-5448`).
- Memory-facing code integrates through `copy_from`, `copy_to`, and alignment tags. The tags affect both compile-time contracts and emitted alignment assumptions via `__builtin_assume_aligned` (`simd.h:188-220`, `:5512-5528`).
- Mask-aware algorithms integrate through `where(...)`, allowing partial updates, masked loads/stores, and masked reductions without exposing backend mask encodings (`simd.h:3514-3822`, `:3921-4008`).
- Conversion layers integrate across ABI boundaries through `simd_abi::deduce_t`, `rebind_simd_t`, `resize_simd_t`, `static_simd_cast`, and `simd_bit_cast`, which are important when higher-level library code needs to repackage vectors without hardcoding a target ABI (`simd.h:3134-3190`, `:3203-3338`).

## Risks

- Correctness depends heavily on backend trait specializations. This header assumes `_SimdTraits`, `_SimdImpl`, and `_MaskImpl` provide a large set of operations with consistent semantics; a mismatch in any specialization can silently break broad swaths of the public API (`simd.h:3657-3725`, `:4740-4777`, `:5512-5683`).
- Alignment flags can create undefined behavior if callers overstate memory alignment, because `vector_aligned_tag` and `overaligned_tag` feed directly into `__builtin_assume_aligned` (`simd.h:200-220`).
- Shift operators intentionally diagnose undefined behavior for negative or oversized scalar shifts, which means callers relying on wraparound-like behavior will fail under UB checking or debug configurations (`simd.h:5383-5419`).
- Mask queries `find_first_set` and `find_last_set` are UB on empty masks and explicitly call `__invoke_ub`; users must guard with `any_of` or similar before calling them (`simd.h:5203-5242`).
- The API surface is partially controlled by feature macros such as `_GLIBCXX_SIMD_ENABLE_STATIC_CAST`, `_GLIBCXX_SIMD_ENABLE_IMPLICIT_MASK_CAST`, and `__GXX_CONDITIONAL_IS_OVERLOADABLE`, so behavior and available overloads can change across build configurations (`simd.h:5487-5494`, `:4847-4863`, `:5046-5088`, `:5661-5672`).
- This is an experimental TS header under `include/experimental`, so downstream code must expect possible API or ABI evolution compared with stable standard library facilities.

## Test/Build Signals

- The file is guarded by `#if __cplusplus >= 201703L`, so successful use requires at least C++17 mode (`simd.h:28`).
- Architecture-specific compilation paths are selected by `_GLIBCXX_SIMD_*` feature macros; a working build therefore depends on compiler target flags and supported intrinsic headers matching the chosen backend (`simd.h:44-56`, `:227-356`).
- The header contains many `constexpr`, `static_assert`, SFINAE constraints, and deleted overloads, which means a substantial portion of validation happens at compile time rather than through runtime tests (`simd.h:3122-3190`, `:3518`, `:3633-3643`, `:3824-3830`).
- `_GLIBCXX_DEBUG_UB` and `__invoke_ub` hooks indicate dedicated debug/build modes for surfacing misuse such as out-of-range access, invalid shifts, or empty-mask queries (`simd.h:34-35`, `:4897-4913`, `:5203-5242`, `:5383-5419`).
- No separate build or test command was run for this work item; the signals above are inferred strictly from the listed header and its compile-time structure.

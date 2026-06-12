# Research: sources/gcc/libstdc++-v3/include/bits/simd_vec.h

## Purpose
This is the core C++26 `<simd>` vector implementation header for libstdc++. It defines `std::simd::basic_vec`, vector arithmetic/comparison/select operations, loading and storing, conversions to native/GCC/x86 vector forms, chunking/concatenation/permutation helpers, and the reduction kernels used by `simd_reductions.h`.

## Important APIs/data structures
- Disabled primary template `basic_vec<_Tp, _Ap>` provides hard compile-time failures for unsupported type/ABI combinations.
- `_VecBase` supplies iterators, `size`, deleted cross-size constructors, and most free binary operators implemented in terms of compound assignment.
- `_LoadCtorTag` marks internal load constructors.
- `basic_vec<_Tp, _Ap>` has two major implementations:
  - `_Ap::_S_nreg == 1`: single-register/vector storage with `_M_data`, `_DataType`, `_NativeVecType`, and optional scalar/partial-vector handling.
  - `_Ap::_S_nreg > 1`: recursive multi-register composition with `_M_data0` and `_M_data1`.
- Important internal helpers:
  - `_S_static_permute`, `_M_chunk`, `_S_concat`.
  - `_M_elements_shifted_to_front`, `_M_pad_to_T_with_value`, `_M_reduce_to_half`, `_M_reduce_tail`, `_M_reduce`.
  - `_S_partial_load`, `_S_masked_load`, `_M_store`, `_S_partial_store`, `_S_masked_store`.
  - math helpers such as `_M_isnan`, `_M_isinf`, `_M_isunordered`, `_M_abs`, `_M_fabs`.
- Public-facing operations include broadcast, generator, conversion, load-from-range constructors, subscripting, unary and compound arithmetic/bitwise/shift operators, comparisons, and `__select_impl`.

## Control flow
- Construction branches heavily by ABI shape and conversion category:
  - trivial broadcast fills `_M_data`,
  - generator constructors expand `_IotaArray` indices,
  - conversion constructors use recursive chunking for multi-register inputs and `__vec_cast` for single-register cases,
  - load constructors prefer `memcpy` for trivially convertible data and element-wise conversion otherwise.
- Most binary operators are layered:
  - `_VecBase` defines `operator+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>` as copy-then-compound-assignment wrappers,
  - concrete `basic_vec` specializations implement the compound operators.
- Single-register arithmetic has special branches for tricky semantics:
  - partial signed integral vectors use unsigned reinterpretation plus overflow checks to avoid UB in padding lanes while still triggering UBsan on active lanes,
  - some targets force evaluation via `float` for smaller floating types,
  - integral division may convert through floating-point on x86 when profitable,
  - shift operators enforce preconditions against negative or oversized shifts.
- Reduction flow is the most complex logic in the file:
  - size 1 returns lane 0 directly,
  - power-of-two widths reduce by halves or shuffle-neighbor patterns,
  - non-power-of-two widths are split into chunk plus tail and combined through `_M_reduce_tail`,
  - partial vectors may be padded with identity values using `_M_pad_to_T_with_value`,
  - special x86/SSE2 paths optimize byte multiplies, 128-bit shuffle reductions, and wide-register decompositions.
- Multi-register vectors recurse almost everywhere: loads/stores, comparisons, selection, math classification, and reductions all delegate to `_M_data0`/`_M_data1`.
- `__select_impl` chooses between vector values using mask representations:
  - bitmask ABIs use x86 blend helpers when available,
  - vector-mask ABIs use bitwise blend patterns or direct ternary selection,
  - scalar size-1 vectors branch on `__k[0]`.

## Dependencies
- Includes `simd_mask.h` and `simd_flags.h`, plus `<bits/utility.h>`, `<bits/stl_function.h>`, and `<cmath>`.
- Depends on the internal ABI/type system, `vec_ops.h` machinery reached through `simd_mask.h`, load/store flags, range concepts, and mask selection helpers.
- On x86 builds it uses helpers from `simd_x86.h` indirectly through mask operations, comparisons, blends, and masked memory paths.

## Integration points
- `simd_reductions.h` is essentially a wrapper over `_M_reduce` defined here.
- `simd_mask.h` depends on this header for vector conversions from masks and for `vec<_T, _S_size>` selection targets.
- Range-based constructors and load/store helpers connect `<simd>` vectors to contiguous containers and user buffers.
- Native/GCC vector builtin conversions and optional Intel intrinsic conversions make this class the bridge between standard `<simd>` APIs and compiler/backend-specific vector types.
- The recursive multi-register layout mirrors the recursive mask layout so masks and vectors can be chunked, concatenated, compared, and selected coherently.

## Risks
- This file mixes abstract `<simd>` semantics with low-level backend assumptions; correctness depends on layout, aliasing, padding, and vector builtin behavior all lining up.
- Partial-vector handling is subtle. Several operators intentionally tolerate arbitrary padding-lane contents while preserving sanitizer visibility for active-lane UB.
- Reduction code contains many architecture- and width-specific branches; missed backend optimizations or incorrect feature assumptions can produce either performance cliffs or semantic bugs.
- Recursive multi-register composition assumes contiguous memory layout and stable ABI splitting; any mismatch would break loads, stores, comparisons, and aliasing-based subscripting.
- Conversion paths between scalar, builtin vector, Intel intrinsic, and recursive vector forms are numerous and difficult to exhaustively reason about without targeted tests.

## Test/build signals
- Header is enabled only for C++26 builds.
- It contains many `static_assert`s and constrained overloads that act as compile-time validation for ABI splits, size matching, load/store legality, and conversion rules.
- Comments cite active defect reports and bug references (`P4042R0`, PR121274/121284/121296/121688, LWG notes), indicating known fragile areas that deserve regression coverage.
- Runtime-sensitive paths are decorated with `[[gnu::always_inline]]`, suggesting expected use in performance-critical code where wrapper abstraction should disappear after inlining.

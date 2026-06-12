# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_ppc.h

## Purpose
This header provides PowerPC-specific corrections for the experimental SIMD backend, focused on areas where AltiVec/VMX semantics differ from the scalar C++ model. Its main role is to repair shift behavior for small element widths and to provide an efficient mask popcount implementation.

## Important APIs and Data Structures
- `_SimdImplPpc<_Abi>` extends `_SimdImplBuiltin<_Abi>` and overrides:
  - `_S_bit_shift_left` for vector-vector and vector-scalar shift counts.
  - `_S_bit_shift_right` for vector-vector and vector-scalar shift counts.
- `_MaskImplPpc<_Abi>` extends `_MaskImplBuiltin<_Abi>` and overrides:
  - `_S_popcount(simd_mask<_Tp, _Abi>)`
- The file uses `_SimdWrapper<_Tp, _Np>` and builtin mask/vector storage types supplied by the common SIMD infrastructure.

## Control Flow
- Inclusion is guarded by `__ALTIVEC__`; if AltiVec/VMX is not available, compilation stops with `#error`.
- Shift overrides follow a repair pattern:
  1. Delegate to `_Base::_S_bit_shift_left/right`.
  2. Detect the problematic case where `sizeof(_Tp) < sizeof(int)`.
  3. Apply fixups so the result matches scalar C++ semantics instead of PPC hardware modulo-shift behavior.
- Left shifts:
  - For vector shift counts, lanes whose shift count is at least the element bit width are masked to zero.
  - For scalar shift counts, counts greater than or equal to the element width return an all-zero vector for small integer element types.
- Right shifts:
  - For unsigned small types, oversized shifts produce zero.
  - For signed small types, oversized shifts are clamped to `nbits - 1`, preserving arithmetic-sign propagation behavior.
  - The vector-count version rewrites offending per-lane shift counts with `_Base::_S_masked_assign`.
- `_S_popcount` uses three paths:
  1. Power10 vector mask count intrinsic `vec_cntm` when `__have_power10vec` is available.
  2. `vec_sums` for element widths at least `int`.
  3. `vec_sum4s` plus `vec_sums` for narrower element sizes.

## Dependencies
- Requires C++17 or later.
- Requires AltiVec/VMX support via `__ALTIVEC__` and includes `<altivec.h>`.
- Depends on generic SIMD backend types and helpers such as `_SimdImplBuiltin`, `_MaskImplBuiltin`, `_SimdWrapper`, `_Base::_S_masked_assign`, and intrinsic bitcast utilities.
- Uses PowerPC feature macro `__have_power10vec` to select the best mask-popcount path.

## Integration Points
- This file plugs into the generic experimental SIMD ABI machinery as a backend specialization for PowerPC targets.
- `simd_math.h` and higher-level arithmetic operators rely on shift semantics matching scalar C++; these PPC overrides are part of preserving that contract.
- Mask summary routines elsewhere in the library can use `_MaskImplPpc::_S_popcount` for `all_of`/`any_of`-style logic and population counts.

## Risks
- The header is small, but it fixes correctness-sensitive undefined-behavior boundaries. A bug here would produce architecture-specific divergence from scalar C++ semantics.
- Shift repair only targets element sizes smaller than `int`; if surrounding assumptions about PPC hardware semantics change, the narrow scope could miss new cases.
- `_S_popcount` relies on PowerPC vector sum conventions and sign encoding of mask lanes; incorrect interpretation of mask representation would corrupt higher-level mask queries.

## Test/Build Signals
- Hard compile-time gate: `#ifndef __ALTIVEC__` emits an error.
- Optional accelerated path for `_S_popcount` is selected by `__have_power10vec`.
- Comments explicitly explain the PPC hardware mismatch for byte and halfword shifts, signaling a known correctness hazard that should be covered by architecture-specific tests.

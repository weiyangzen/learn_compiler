# Research: sources/gcc/libgfortran/ISO_Fortran_binding.h

## Purpose
`ISO_Fortran_binding.h` is libgfortran’s public C header for the ISO Fortran 2018 C descriptor interface. It defines descriptor structs, standard constants, type codes, and the CFI API used by C code interoperating with Fortran procedures and objects.

## Important APIs/data structures
- Core constants:
  - `CFI_VERSION`, `CFI_MAX_RANK`
  - attribute constants `CFI_attribute_pointer`, `CFI_attribute_allocatable`, `CFI_attribute_other`
  - error/status constants `CFI_SUCCESS` through `CFI_ERROR_OUT_OF_BOUNDS`
- Fundamental typedefs:
  - `CFI_index_t`, `CFI_rank_t`, `CFI_attribute_t`, `CFI_type_t`
- `CFI_dim_t` stores lower bound, extent, and stride multiplier.
- `CFI_cdesc_t` is the flexible-array descriptor type with `base_addr`, `elem_len`, version, rank, attribute, type, and trailing `dim[]`.
- Convenience macros:
  - `CFI_CDESC_TYPE_T(r, base_type)`
  - `CFI_CDESC_T(r)`
- Public API functions:
  - `CFI_address`
  - `CFI_allocate`
  - `CFI_deallocate`
  - `CFI_establish`
  - `CFI_is_contiguous`
  - `CFI_section`
  - `CFI_select_part`
  - `CFI_setpointer`
- Extensive type-code macros encode intrinsic category plus kind using `CFI_type_kind_shift` and `CFI_type_mask`, including logic for `int128`, `long double`, and `_Float128`.

## Control flow
The header itself is declarative, but it encodes the runtime contract that C callers follow: establish or allocate descriptors, derive addresses/sections, and hand those descriptors to interoperable Fortran code. The macro logic for `long double` and `_Float128` performs compile-time feature classification based on compiler-provided or `float.h` macros.

## Dependencies
- Standard headers: `<stddef.h>`, `<stdint.h>`, and conditionally `<float.h>`.
- Requires a compiler environment that may provide feature macros like `__SIZEOF_INT128__`, `__LDBL_*`, and `__FLT128_*`.
- Uses `extern "C"` when compiled as C++.

## Integration points
- Installed as a public libgfortran header for external C/C++ consumers.
- Must match libgfortran’s implementation of the CFI functions and GCC’s interpretation of interoperable Fortran descriptors.
- Referenced from the libgfortran build through `Makefile.am` as `gfor_c_HEADERS`.

## Risks
- This header is an external ABI contract; changing field order, macro values, or error codes is highly breaking.
- Type-detection logic for `long double` and `_Float128` is target-sensitive and intentionally errors out on unknown encodings.
- Some error codes (`CFI_FAILURE`, `CFI_INVALID_STRIDE`) are GCC-specific extensions, so external consumers must not assume pure-standard portability.

## Test/build signals
- The header compiling cleanly under C and C++ is a baseline signal.
- Stronger validation comes from interoperability tests that allocate descriptors, take sections, and pass derived types/character arrays between C and Fortran.
- Porting to new targets should specifically exercise the long-double and float128 macro branches.

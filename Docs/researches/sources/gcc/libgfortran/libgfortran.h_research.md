# Research: sources/gcc/libgfortran/libgfortran.h

## Purpose
`libgfortran.h` is the central public/internal runtime umbrella header for `libgfortran`. It establishes portability shims, symbol-visibility conventions, fundamental scalar and descriptor types, compile/runtime option structs, and a large catalog of runtime entry-point declarations.

## Important APIs/data structures
- Namespace/visibility macros: `PREFIX`, `IPREFIX`, `internal_proto`, `export_proto`, `iexport_proto`, `iexport`.
- Safety/performance macros: `safe_is*`, `likely`, `unlikely`, `GFC_ASSERT`.
- Array-descriptor model: `descriptor_dimension`, `dtype_type`, `GFC_ARRAY_DESCRIPTOR`, `gfc_array_*` typedef families, `GFC_DESCRIPTOR_*` access macros, `GFC_DTYPE_*` tags.
- Core runtime typedefs: `index_type`, `gfc_charlen_type`, `gfc_char4_t`, `gfc_offset`.
- Runtime option state: `options_t`, `compile_options_t`, globals `options` and `compile_options`.
- I/O state and flags around `st_parameter_common` and `IOPARM_*`.
- Broad declaration set for intrinsic helpers, array transforms, string comparison, random seed, bounds checks, and shift/findloc functions.

## Control flow
- There is no runtime control flow in the C sense; the file controls compilation structure.
- Preprocessor branches select platform-specific libc wrappers, symbol visibility behavior, quadmath/IEEE128 support, and available descriptor families.
- Descriptor and dtype macros encode how almost all generated array code navigates shapes, strides, and element kinds.

## Dependencies
- Must include `config.h` first, then system headers, generated GCC Fortran interface headers, and local portability headers such as `c99_protos.h` and `gstdint.h`.
- Many declarations assume generated type macros from configuration and kind-detection steps.

## Integration points
- Nearly every `libgfortran` source file includes this header directly or indirectly.
- Generator templates under `m4/` rely on descriptor macros and exported prototypes declared here.
- I/O code, array intrinsic implementations, and user-facing runtime entry points all share this contract.

## Risks
- Descriptor layout changes would ripple through most runtime code and all generated intrinsic implementations.
- Visibility/alias macros are ABI-critical; mistakes here can break static linking, symbol exports, or hidden/internal call paths.
- The file mixes portability shims, ABI definitions, and function declarations, so local edits carry unusually wide blast radius.

## Test/build signals
- The heavy conditional compilation is itself a build signal: portability across Windows, VMS-like quirks, quadmath, and Power IEEE128 is mediated here.
- Successful compilation of the rest of `libgfortran` is a practical validation of this header because so many translation units depend on it.
- Presence of declarations for generated families such as `cshift0_*` and `cshift1_*` confirms tight coupling between header ABI and M4-generated sources.

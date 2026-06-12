# Research: sources/gcc/libgfortran/runtime/ISO_Fortran_binding.c

## Purpose
- Implements descriptor conversion helpers and the C interoperability runtime defined by `ISO_Fortran_binding.h` for libgfortran.

## Important APIs/Data Structures
- Key entry points: `cfi_desc_to_gfc_desc`, `gfc_desc_to_cfi_desc`, `CFI_address`, `CFI_allocate`, `CFI_deallocate`, `CFI_establish`, `CFI_is_contiguous`, `CFI_section`, `CFI_select_part`, `CFI_setpointer`.
- Bridges between `gfc_array_void` descriptors and `CFI_cdesc_t` descriptors, including shape arrays `CFI_dim_t`.
- Uses descriptor helpers such as `GFC_DESCRIPTOR_LBOUND`, `GFC_DESCRIPTOR_UBOUND`, `GFC_DESCRIPTOR_STRIDE`, and libgfortran’s global `compile_options.bounds_check`.

## Control Flow
- The conversion helpers map data pointers, type/kind encodings, rank, attribute, span, bounds, and strides between gfortran and CFI descriptor layouts.
- Each `CFI_*` API validates arguments when bounds checking is enabled, then performs descriptor or storage manipulation such as allocation, sectioning, contiguity checks, or pointer association.
- `CFI_section` is the most involved path: it normalizes optional bounds/strides, checks rank reduction via zero strides, validates bounds, computes the new base address, and writes the result descriptor dimensions.

## Dependencies
- Depends on `libgfortran.h`, `ISO_Fortran_binding.h`, `string.h`, and `inttypes.h`.
- Uses standard allocation routines `calloc` and `free`, standard I/O via `fprintf(stderr, ...)`, and the libgfortran descriptor ABI.

## Integration Points
- Forms the runtime half of Fortran 2018 C descriptor interoperability and is called by frontend-lowered interop code as well as user C code using the `CFI_*` APIs.
- The comments note that some descriptor conversion is emitted directly by newer GCC frontends, but these helpers remain as runtime implementations.

## Risks
- This file encodes subtle interoperability rules: assumed-size arrays, lower-bound handling, character lengths, complex size doubling, and rank reduction via zero strides.
- Bounds-check diagnostics are extensive but only active when enabled, so silent misuse is still possible in unchecked builds.
- Any divergence between frontend-emitted descriptor semantics and these runtime helpers could break mixed-version or edge-case interoperability.

## Test/Build Signals
- Strong tests include descriptor round-trips, contiguous versus noncontiguous sections, character/derived-type establishment, and invalid-argument error codes.
- Build success requires the CFI header ABI and libgfortran descriptor macros to stay synchronized.

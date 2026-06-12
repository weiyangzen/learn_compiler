# Research: sources/gcc/libgfortran/generated/maxloc1_16_m2.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for unsigned integer(kind=2) input with 16-byte result indices. It reduces along one dimension, returning maximal 1-based positions for each remaining slice, with mask and `BACK` support.

## Important APIs/Data Structures
- Exported functions are `maxloc1_16_m2`, `mmaxloc1_16_m2`, and `smaxloc1_16_m2`.
- `gfc_array_i16` is the destination descriptor, `gfc_array_m2` is the source descriptor, and `gfc_array_l1` is the optional mask descriptor.
- Uses `pdim` plus `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control Flow
The implementation validates the selected dimension, computes the scan length and source stride for that dimension, and collapses the remaining dimensions into outer-loop extent and stride arrays. It allocates or validates the reduced-rank result descriptor and returns immediately if any retained extent is zero. The inner slice scan initializes an unsigned sentinel and updates the 1-based result location when the current element exceeds the best-so-far, or equals it when `back` is true. The masked variant advances a normalized logical mask alongside the source and writes `0` when a slice has no selected values. The scalar-mask routine delegates for true or null masks and otherwise fills the entire output with zeros.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Compilation requires `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_16`, with optional behavior controlled by `GFC_UINTEGER_2_INFINITY`, `GFC_UINTEGER_2_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Used for compiler-lowered `MAXLOC` reductions on unsigned 2-byte arrays with kind-16 index results. It must align with libgfortran’s descriptor ABI, reduced-rank return allocation, and mask coercion rules.

## Risks
Zero-based `dim` conversion and outer-loop rollover are the main structural hazards. Unsigned sentinel bootstrapping can be fragile when no infinity macro is present. Generated duplication makes manual one-off fixes risky.

## Test/Build Signals
The file includes no direct tests. Useful signals are successful feature-gated builds, runtime tests that cover false masks and noncontiguous slices, and bounds-check-enabled executions that validate return-shape and mask-extent rules.

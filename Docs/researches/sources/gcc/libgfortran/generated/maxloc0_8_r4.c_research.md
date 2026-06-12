# Research: sources/gcc/libgfortran/generated/maxloc0_8_r4.c

## Purpose
Implements the libgfortran full-array `MAXLOC` specialization for `REAL(KIND=4)` input. It computes a rank-1 vector of 8-byte indices identifying the maximum element and supports array masks, scalar masks, and `BACK`.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_r4`, `mmaxloc0_8_r4`, `smaxloc0_8_r4`.
- Uses `gfc_array_i8` for the output, `gfc_array_r4` for the source, and `gfc_array_l1` for optional masks.
- Core metadata helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime services include `xmallocarray`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The routine validates the source rank, prepares or verifies the result descriptor, and caches stride/extent/count state for a full descriptor walk. If any dimension extent is non-positive, it returns a zero vector. The unmasked loop then iterates all elements with odometer-style rollover, using `-INFINITY` or `-HUGE` as the initial real sentinel and an optional `QUIET_NAN` bootstrap to seed `maxval`. Later updates use `>` or `>=` depending on `back`. The masked path adds parallel logical-mask stepping after converting masks to logical-1 addressing. The scalar-mask entry point delegates to the core routine when appropriate and otherwise returns zeros.

## Dependencies
Requires `libgfortran.h` and `assert.h`. It is compiled when `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_8` are defined; optional branches depend on `GFC_REAL_4_INFINITY`, `GFC_REAL_4_HUGE`, `GFC_REAL_4_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Serves compiler-lowered `MAXLOC` for kind-4 real arrays returning 8-byte indices. It relies on the shared libgfortran array descriptor ABI and the common logical-mask normalization helper.

## Risks
Real-specific NaN bootstrap behavior is subtle and easy to disturb in generated code. `BACK` changes equal-value tie semantics, and sliced arrays depend on correct descriptor strides. A bug here likely exists in the other generated real-kind siblings too.

## Test/Build Signals
This source has no standalone tests. Useful evidence comes from compilation under the required feature guards, runtime regression tests covering NaN and masked cases, and bounds-check-enabled runs that exercise descriptor and extent validation.

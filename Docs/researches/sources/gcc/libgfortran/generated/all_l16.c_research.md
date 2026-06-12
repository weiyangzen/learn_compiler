# Research: sources/gcc/libgfortran/generated/all_l16.c

## Purpose
Implements the `ALL` intrinsic variant that stores its reduced logical result in kind-16 elements while reading a logical source array of any supported kind.

## Important APIs/Data Structures
- Exported symbol `all_l16`.
- Result descriptor type `gfc_array_l16`; source descriptor type `gfc_array_l1` used as the generic logical array ABI.
- Descriptor and runtime helpers from `libgfortran.h`, plus `GFOR_POINTER_TO_L1` for source normalization.

## Control Flow
The routine mirrors the generic `ALL` reduction pattern: normalize `DIM`, compute output shape by removing one axis, allocate or validate the destination descriptor, and initialize section counters/strides. It then iterates section by section, scanning the reduced dimension until a false value appears. If no false value is found, it writes logical true into the kind-16 destination element; zero-length reductions also write true.

## Dependencies
- Enabled only when `HAVE_GFC_LOGICAL_16` is defined.
- Shares the generic logical-source handling used across `ALL` variants.

## Integration Points
- Used by libgfortran when the Fortran caller expects a kind-16 logical result from `ALL`.
- Depends on configure-time kind detection to expose `HAVE_GFC_LOGICAL_16`.

## Risks
- The result kind differs from the normalized source view, so descriptor mismatches are easier to trigger if callers pass a wrongly typed return buffer.
- Any bug in shape allocation propagates across every result element because the traversal is descriptor-driven.

## Test/Build Signals
- Compilation requires kind-16 logical support in the configured runtime.
- Bounds-checked executions should reject incorrect preallocated result extents.
- Behavioral tests should verify that true/false semantics match other `ALL` kinds and only representation width changes.

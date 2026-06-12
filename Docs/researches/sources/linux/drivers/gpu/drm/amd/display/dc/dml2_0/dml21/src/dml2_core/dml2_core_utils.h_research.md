# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.h

## Purpose
`dml2_core_utils.h` declares the reusable utility API for DML2 core calculations and display configuration normalization.

## Important APIs/Data Structures
- Declares arithmetic, string conversion, source-format classification, mode-support logging, BPP calculation, rounding, active-pipe counting, and pipe-plane mapping helpers.
- Declares tiling/swizzle helpers, QoS/min-UCLK index lookup, implicit SubVP expansion, encoder/link-rate classifiers, ODM split detection, and frame-time calculation.
- Public parameters reference `dml2_display_cfg`, `display_configuation_with_meta`, `dml2_core_scratch`, stream/plane descriptors, SoC tables, and support-info structures.

## Control Flow
No runtime control flow exists in the header. It establishes the utility contract implemented by `dml2_core_utils.c`.

## Dependencies
It includes `dml2_internal_shared_types.h`, `dml2_debug.h`, and `lib_float_math.h`, exposing internal DML2 structures and math/logging dependencies to consumers.

## Integration Points
Core calculation files include this header when they need shared display-format, mapping, p-state, SVP, or encoder helper behavior. It bridges raw display config fields and internal DML2 calculation state.

## Risks
- Because it exposes many unrelated helpers, changes can force broad recompilation and accidental coupling.
- Several functions use output pointers and fixed DML2 array conventions; callers must honor plane/stream counts and buffer sizes.
- Naming includes `expand_implict_subvp`, preserving the misspelling in the API and making future search/renaming delicate.

## Test/Build Signals
Compile tests should ensure all declarations match definitions. Runtime validation should exercise format classification, DP/encoder classification, SubVP expansion, and DPM/QoS index lookup against representative display configs.

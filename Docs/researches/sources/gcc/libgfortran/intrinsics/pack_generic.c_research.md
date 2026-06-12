# Research: sources/gcc/libgfortran/intrinsics/pack_generic.c

## Purpose
This file implements the generic `PACK` intrinsic, supporting both array-valued and scalar logical masks and both generic and character element representations.

## Important APIs/Data Structures
The main workers are `pack_internal` for array masks and `pack_s_internal` for scalar masks. Exported interfaces include `pack`, `pack_char`, `pack_char4`, `pack_s`, `pack_s_char`, and `pack_s_char4`. Like the shift/unpack code, it relies on descriptor metadata, mask normalization via `GFOR_POINTER_TO_L1`, and fast typed helpers such as `pack_i4` and `pack_r8`.

## Control Flow
For array masks, the code first normalizes logical-kind access, checks for zero-sized extents, and counts output elements either from `VECTOR` extent or by counting true mask entries. It then allocates or bounds-checks the result, tries fast typed dispatch based on dtype and alignment, and otherwise walks source and mask descriptors in element order, copying selected elements into the rank-1 result and then appending any trailing `VECTOR` fill values. The scalar-mask variant simplifies the selection logic to either copy the whole source array or skip directly to vector fill.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, descriptor helpers, `count_0`, typed `pack_*` kernels, and compile-time bounds-check support.

## Integration Points
This is a central transformational-intrinsic implementation. It bridges front-end semantics, descriptor allocation, typed specialization, and generic bytewise fallback, mirroring patterns seen in `UNPACK` and `CSHIFT`.

## Risks
The file combines allocation logic, bounds checking, type dispatch, logical-kind normalization, and descriptor traversal, so there are several coupled failure modes. The documented `REAL(16)` dtype ambiguity is a known technical debt area. It also assumes vector length constraints are already valid per the Fortran contract.

## Test/Build Signals
Tests should cover array and scalar masks, present and absent vectors, zero-sized arrays, misaligned generic paths, character element kinds, and bounds-check behavior with preallocated result descriptors.

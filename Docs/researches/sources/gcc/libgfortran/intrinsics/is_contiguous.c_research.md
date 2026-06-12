# Research: sources/gcc/libgfortran/intrinsics/is_contiguous.c

## Purpose
This file implements the `IS_CONTIGUOUS` intrinsic for array descriptors.

## Important APIs/Data Structures
The exported routine is `is_contiguous0(const array_t * const restrict array)`, returning `GFC_LOGICAL_4`. It uses descriptor rank, stride, and extent macros.

## Control Flow
Starting with an expected extent multiplier of 1, the function walks dimensions in descriptor order and requires each dimension’s stride to equal the current expected contiguous stride. After each dimension it multiplies the expected stride by that dimension’s extent. Any mismatch yields false; otherwise the descriptor is considered contiguous.

## Dependencies
It depends on `libgfortran.h` and descriptor macros.

## Integration Points
This is a small but important predicate used by Fortran semantics and potential optimization decisions around descriptor-based arrays.

## Risks
The implementation assumes the descriptor’s stride convention matches simple row-major-like cumulative extents used by libgfortran descriptors. If descriptor layout rules change, this logic must change with them.

## Test/Build Signals
Tests should cover scalars or rank-0-like descriptors if applicable, regular contiguous arrays, sections with nonunit or skipped strides, and zero-extent dimensions.

# Research: sources/llvm-project/libcxx/include/__mdspan/aligned_accessor.h

## Purpose
Implements `aligned_accessor`, an mdspan accessor policy that communicates stronger byte-alignment assumptions for element access.

## Important APIs/Data Structures
Defines `aligned_accessor<_ElementType, _ByteAlignment>` with `element_type`, `reference`, `data_handle_type`, `offset_policy`, `byte_alignment`, constructors from compatible aligned/default accessors, conversion to `default_accessor`, `access`, and `offset`.

## Control Flow
Construction is trivial after static type checks. `access` uses `std::__assume_aligned` on the pointer before indexing, while `offset` returns a rebased pointer preserving the aligned accessor policy.

## Dependencies
Depends on `default_accessor`, `__memory/assume_aligned.h`, `size_t`, and type traits for array/abstract/convertibility checks.

## Integration Points
Used by `mdspan` as an accessor policy alternative to `default_accessor`, enabling optimized code generation when users know data alignment.

## Risks
The byte-alignment template argument must reflect reality; incorrect assumptions can cause undefined behavior or miscompiled vectorized code. Conversions must preserve const-correctness and alignment divisibility constraints.

## Test/Build Signals
Tests should compile aligned mdspans, conversion paths, const element access, offset behavior, and runtime assertions for invalid assumptions where enabled.

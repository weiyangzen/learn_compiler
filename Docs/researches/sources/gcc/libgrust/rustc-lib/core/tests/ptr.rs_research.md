# Research: sources/gcc/libgrust/rustc-lib/core/tests/ptr.rs

## Purpose
Exercises raw-pointer utilities in `core::ptr`, covering slice construction, raw reads and writes, null handling for sized and unsized pointees, pointer arithmetic, memory fill/copy helpers, `NonNull`, and `align_offset`.

## Important APIs/data structures
- Raw pointer constructors and helpers: `null`, `null_mut`, `slice_from_raw_parts`, `copy`, `write_bytes`
- Pointer methods: `is_null`, `as_ref`, `as_mut`, `offset`, `wrapping_offset`, `align_offset`
- `NonNull<[i32]>`
- Test-local packed structs in the `align_offset` coverage to validate weird strides

## Control flow
The file starts with direct sanity tests for slice reconstruction and raw mutation through casts. It then systematically checks nullability and reference conversion on sized values, slices, and trait objects. Middle sections verify arithmetic over arrays and buffers plus `write_bytes` and unsized `NonNull`. The tail end performs algorithmic validation of `align_offset`, first for zero-sized types and stride-1 pointers, then by brute-force comparison against a naive implementation for several packed struct sizes.

## Dependencies
- Depends on `core::ptr::*` and `core::cell::RefCell`.
- Uses heap allocations (`Vec`) and trait objects in the test runtime.
- Uses `std::mem::size_of` and printing to stderr in the alignment diagnostic path.

## Integration points
- Encodes a wide contract for raw-pointer APIs relied upon by unsafe internals throughout `core` and `std`.
- The `align_offset` tests are especially integration-sensitive because allocator, slice, and SIMD code often depend on correct alignment stepping.

## Risks
- Unsafe tests inherently assume no UB in the harness itself; mistakes here can mask library issues.
- `align_offset` expectations are implementation-sensitive but intentionally thorough, so algorithm changes must preserve exact externally visible results.
- Trait-object and slice null tests rely on correct metadata handling for fat pointers.

## Test/build signals
- Mixture of direct assertions and brute-force search gives both local and broad confidence.
- Several tests cover unsized pointer cases that often regress in compiler/runtime changes.

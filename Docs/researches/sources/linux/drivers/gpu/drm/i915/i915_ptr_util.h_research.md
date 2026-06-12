# Research: sources/linux/drivers/gpu/drm/i915/i915_ptr_util.h

## Purpose
`i915_ptr_util.h` provides low-level pointer tagging and pointer arithmetic helpers used inside i915. It supports packing small bit fields into aligned pointers, masking/unmasking page-aligned pointers, converting UAPI integer addresses to typed pointers, and using `container_of` with sparse-friendly `__user` pointers.

## Important APIs/data structures
- `ptr_mask_bits(ptr, n)` clears the low `n` bits of a pointer-like value.
- `ptr_unmask_bits(ptr, n)` returns the low `n` tagged bits.
- `ptr_unpack_bits(ptr, bits, n)` stores the low bits into `*bits` and returns the masked pointer.
- `ptr_pack_bits(ptr, bits, n)` ORs checked low bits into a pointer and asserts they fit with `GEM_BUG_ON`.
- `ptr_inc` and `ptr_dec` increment/decrement pointer values by one address unit after integer conversion.
- `page_mask_bits`, `page_unmask_bits`, `page_pack_bits`, and `page_unpack_bits` specialize the generic helpers for `PAGE_SHIFT`.
- `ptrdiff` returns the byte-like pointer difference expression for two `void *` values as `ptrdiff_t`.
- `u64_to_ptr(T, x)` typechecks a `u64` and converts it to a typed pointer.
- `container_of_user` mirrors `container_of` for `__user` pointers while preserving sparse annotations and type checks.

## Control flow
- Most helpers are statement-expression macros that evaluate inputs, manipulate integer representations, and return a value of the original pointer type.
- `ptr_pack_bits` has a runtime bug assertion if the supplied bits do not fit in the requested low-bit field.
- `container_of_user` computes the containing user pointer by subtracting `offsetof(type, member)` from the member pointer.

## Dependencies
- Includes Linux type definitions.
- Relies on kernel macros such as `BIT`, `PAGE_SHIFT`, `GEM_BUG_ON`, `typecheck`, `uintptr_t`, `BUILD_BUG_ON_MSG`, `__same_type`, `typeof_member`, and `offsetof` being available through the surrounding i915/kernel include environment.

## Integration points
- Useful wherever i915 stores small flags in aligned pointers, especially page pointers or objects with guaranteed low zero bits.
- `u64_to_ptr` is relevant to code translating UAPI integer pointer fields into typed kernel pointer values.
- `container_of_user` supports UAPI struct member pointer handling without losing sparse checking.

## Risks
- Pointer tagging assumes alignment that leaves the low bits unused. Passing an insufficiently aligned pointer or too many bits can corrupt the address.
- These macros use GNU C extensions and type inference; misuse can evaluate unexpected types even if the macro preserves the apparent pointer type.
- `ptr_inc`/`ptr_dec` operate on integer address values, not array element units, so they are only appropriate for explicit address tagging cases.
- `u64_to_ptr` should not be used as a substitute for safe user-copy handling or pointer validation.

## Test/build signals
- Compile-time type checking is the main signal for `u64_to_ptr` and `container_of_user`.
- Runtime assertions in `ptr_pack_bits` can catch oversized tag values in debug builds.
- Unit or selftest coverage should exercise pack/unpack round trips for page-aligned pointers and sparse builds should validate `container_of_user` annotations.

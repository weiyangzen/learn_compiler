# Research: sources/linux/include/linux/bitops.h

## Purpose
`bitops.h` is the central kernel interface for single-word and memory-backed bit manipulation. It bridges generic C implementations, architecture-specific operations, compile-time constant folding, bit counting, rotations, sign extension, and atomic mask-update primitives.

## Important APIs/Data Structures
- Size conversions: `BITS_TO_LONGS()`, `BITS_TO_U64()`, `BITS_TO_U32()`, `BITS_TO_BYTES()`, `BYTES_TO_BITS()`.
- Bit operation macro dispatcher: `bitop()` selects constant-friendly generic helpers when arguments are compile-time constants.
- Non-atomic operations: `__set_bit()`, `__clear_bit()`, `__change_bit()`, `__test_and_set_bit()`, `__test_and_clear_bit()`, `__test_and_change_bit()`, plus `test_bit()` and `test_bit_acquire()`.
- Counting and scanning helpers: `hweight_long()`, `fls_long()`, `get_bitmask_order()`, `get_count_order()`, `get_count_order_long()`, `__ffs64()`, `fns()`, `parity8()`.
- Rotate/sign helpers: `rol64()`, `ror64()`, `rol32()`, `ror32()`, `rol16()`, `ror16()`, `rol8()`, `ror8()`, `sign_extend32()`, `sign_extend64()`.
- Pointer and atomic update helpers: `assign_bit()`, `__assign_bit()`, `__ptr_set_bit()`, `__ptr_clear_bit()`, `__ptr_test_bit()`, `set_mask_bits()`, and `bit_clear_unless()`.

## Control Flow
The header first imports generic non-atomic bitops, defines `bitop()` to choose constant or runtime implementations, then includes `<asm/bitops.h>` so architectures can provide optimized primitives. Static assertions verify that arch, generic, const, and exported prototypes match. Inline helpers then layer common arithmetic and transformation logic on top of the primitive ffs/fls/hweight operations.

## Dependencies
It includes `asm/types.h`, `linux/bits.h`, `linux/typecheck.h`, `uapi/linux/kernel.h`, `asm-generic/bitops/generic-non-atomic.h`, and `asm/bitops.h`. It also depends on architecture definitions for atomic bitops, compiler builtins, `READ_ONCE()`, and `try_cmpxchg()` in kernel builds.

## Integration Points
This file underpins `bitmap.h`, queue flag tests in block headers, pointer tagging helpers, feature bit masks, and architecture-specific optimized paths. Consumers need to choose atomic public operations for shared state and underscored non-atomic operations only where serialization is already guaranteed.

## Risks
The non-atomic helpers are easy to misuse on concurrently accessed memory. `__ffs64()` is undefined for zero input and requires callers to check first. Pointer bit helpers assume low bits are available for tagging, which is only valid for sufficiently aligned pointers. Compile-time dispatch is sensitive to type and address expressions, so odd macro arguments can change which implementation is selected.

## Test/Build Signals
Useful signals are successful builds on multiple architectures, sparse/typecheck cleanliness for `__bitwise` users, and no static assertion failures from arch bitop prototypes. Runtime validation comes from bitops/bitmap selftests and concurrency tests for flag manipulation paths.

# Research: sources/linux/arch/x86/include/asm/word-at-a-time.h

## Purpose
This header provides x86-optimized word-at-a-time primitives for scanning memory for zero bytes and for safely loading potentially unaligned machine words, which are common building blocks for string and pathname handling in the kernel.

## Important APIs/data structures
- `struct word_at_a_time` stores two repeated-byte constants, `one_bits` and `high_bits`.
- `WORD_AT_A_TIME_CONSTANTS` initializes those constants as repeated `0x01` and `0x80` bytes.
- `has_zero()` detects whether a machine word contains any zero byte and returns the matching high-bit mask through `bits`.
- `prep_zero_mask()`, `create_zero_mask()`, `zero_bytemask()`, and `find_zero()` transform the raw detection mask into byte-position information, with separate 64-bit and 32-bit implementations.
- `load_unaligned_zeropad(const void *addr)` performs an unaligned word load and uses exception-table handling to zero-fill bytes from an unmapped next page if the load crosses a page boundary.

## Control flow
The normal usage pattern is: load a word, call `has_zero()` to detect a zero byte, normalize the mask with `prep_zero_mask()` and `create_zero_mask()`, then derive either a bytemask or the position of the first zero. The exact mask handling differs between 64-bit and 32-bit builds. `load_unaligned_zeropad()` wraps the memory access in assembly labels plus an exception-table fixup so faulting trailing bytes become zero instead of propagating a fault.

## Dependencies
- Includes bit-operation helpers and `linux/wordpart.h`.
- Uses `_ASM_EXTABLE_TYPE` and `EX_TYPE_ZEROPAD`, which must be provided by surrounding architecture exception-table support.
- Depends on `CONFIG_64BIT` to choose the mask-manipulation variant.

## Integration points
- Core kernel string-scanning routines can use these primitives to accelerate searches for NUL terminators or delimiters.
- Safe unaligned loads integrate with x86 exception-fixup machinery to support cross-page scans without explicit bytewise fallbacks.

## Risks
- The bit tricks are compact but non-obvious; accidental changes can silently break string scanning on only one word size.
- `load_unaligned_zeropad()` relies on exception-table semantics. If the fixup type changes or is unavailable, callers could see faults instead of zero-padded loads.
- The 32-bit and 64-bit code paths intentionally differ, so one architecture can regress independently of the other.

## Test/build signals
- Build signal: both 32-bit and 64-bit kernels must compile with the correct variant of mask helpers.
- Runtime signal: string and memory scanning should correctly identify zero bytes, including near page boundaries where unaligned loads may fault on the next page.
- Fault-handling signal: page-crossing loads should be recovered by the zeropad exception fixup instead of crashing the kernel.

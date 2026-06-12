# Research: sources/linux/include/asm-generic/bitops/builtin-__ffs.h

## Purpose
Provides a compiler-builtin implementation of `__ffs` for architectures that choose GCC/Clang builtins over the generic shift sequence.

## Important APIs/Data Structures
Defines inline `__ffs(unsigned long word)` using `__builtin_ctzl(word)`.

## Control Flow
The function delegates directly to the compiler count-trailing-zeros builtin and returns its result.

## Dependencies
Requires a compiler supporting `__builtin_ctzl` and kernel attributes such as `__always_inline` and `__attribute_const__`.

## Integration Points
Can be selected by architecture bitops headers to implement least-set-bit scanning efficiently.

## Risks
Like generic `__ffs`, input must be nonzero; compiler CTZ builtins are undefined for zero. Word size must match `unsigned long`.

## Test/Build Signals
Bitops tests should validate least-set-bit positions under compiler optimization, especially for high bits on 64-bit targets.

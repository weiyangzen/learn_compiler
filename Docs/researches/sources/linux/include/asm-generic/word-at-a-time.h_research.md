# Research: sources/linux/include/asm-generic/word-at-a-time.h

## Purpose
Implements generic word-at-a-time zero-byte detection helpers used by optimized string and user-copy code.

## Important APIs/Data Structures
Important macros/constants include `_ASM_WORD_AT_A_TIME_H`, `WORD_AT_A_TIME_CONSTANTS`, `create_zero_mask`, `zero_bytemask`. Important data structures/types include `word_at_a_time`. Important callable APIs include `prep_zero_mask`, `find_zero`, `has_zero`, `count_masked_bytes`, `create_zero_mask`.

## Control Flow
Compile-time endian selection provides distinct algorithms. Big-endian code prepares masks around high-bit detection; little-endian code uses repeated-one/high-bit constants, creates byte masks, counts masked bytes, and finds the first zero byte.

## Dependencies
Direct includes are `linux/bitops.h`, `linux/wordpart.h`, `asm/byteorder.h`. Configuration-sensitive paths mention `CONFIG_64BIT`.

## Integration Points
Used by generic string scanning routines such as strlen/strnlen-style loops that process machine words before falling back to byte handling.

## Risks
The arithmetic depends on exact unsigned overflow, byte order, word size, and bit-scan semantics. A wrong mask reports zero bytes at the wrong offset and can overread or truncate strings.

## Test/Build Signals
String helper tests, KASAN/KMSAN instrumented boots, and both 32-bit/64-bit plus big/little-endian compile coverage are important.

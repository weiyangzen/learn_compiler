# Research: sources/linux/arch/arm64/lib/strchr.S

## Purpose
This file implements the simple ARM64 `strchr` routine that finds the first occurrence of a character in a NUL-terminated string.

## Important APIs/Data Structures
The exported API is `strchr`, via `__pi_strchr`. It works with byte loads and compare/conditional compare instructions rather than word-at-a-time tricks.

## Control Flow
The function masks the input character to one byte, then loops byte-by-byte until either the target byte matches or the terminating NUL is seen. It rewinds the pointer by one byte before returning either the match address or zero.

## Dependencies
It depends only on assembler support and is selected by [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is one of the exported string primitives provided by the ARM64 architecture library. It complements the more aggressive optimized routines like `strcmp`, `strlen`, and `strncmp`.

## Risks
The implementation is small, so the main risks are off-by-one return handling and incorrect termination when the sought byte is `'\0'`. The code handles the latter via the final compare/select sequence.

## Test/Build Signals
Signals are correct pointers for found characters, zero for missing ones, and correct behavior when searching for the NUL terminator itself.

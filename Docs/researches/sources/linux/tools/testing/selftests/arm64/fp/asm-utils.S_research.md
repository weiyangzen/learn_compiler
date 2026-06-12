# Research: sources/linux/tools/testing/selftests/arm64/fp/asm-utils.S

## Purpose
This file provides freestanding utility routines for arm64 FP/SVE/SME assembly tests.

## Important APIs/Data Structures
It exports `putc`, `puts`, `putdec`, `putdecn`, `puthexb`, `puthexnibble`, `dumphex`, `memcpy`, `memfill_ae`, `memclr`, and `memfill`. It uses raw `__NR_write` syscalls and helper macros from `assembler.h`.

## Control Flow
Printing helpers format characters, strings, decimal numbers, and hex bytes directly to stdout. Memory helpers perform byte-wise copy/fill/clear operations. All routines are minimal and document clobbered registers in comments.

## Dependencies
It depends on arm64 syscall numbers and the local assembler macro header.

## Integration Points
The FP Makefile links `asm-utils.o` into freestanding assembly tests such as `fp-pidbench`, `fpsimd-test`, `sve-test`, `ssve-test`, `za-test`, and `zt-test`.

## Risks
These are not optimized libc replacements. Register clobber expectations must remain accurate because assembly tests call them directly.

## Test/Build Signals
If broken, dependent tests may fail to print diagnostics or may corrupt state around utility calls.

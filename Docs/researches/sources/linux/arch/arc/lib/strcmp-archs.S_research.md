# Research: sources/linux/arch/arc/lib/strcmp-archs.S

## Purpose
Provides the ARCv2 `strcmp()` implementation, optimized for aligned word comparisons with fallback to bytewise scanning.

## Important APIs/Data Structures
- Exports `strcmp`.
- Uses a replicated `0x01010101` constant and mask logic to detect terminating NUL bytes in whole words.

## Control Flow
- If either string pointer is unaligned, it jumps directly to the byte loop.
- Otherwise it loads words from both strings, checks for NUL bytes in the first string, and compares the words.
- On mismatch, it endian-normalizes the compared words and synthesizes the conventional negative/zero/positive return value.
- On NUL detection, it isolates the terminating byte and compares only the relevant prefix.

## Dependencies
- Selected for `CONFIG_ISA_ARCV2`.
- Relies on ARCv2 word operations, `ffs`, and endianness handling.

## Integration Points
- Built via `arch/arc/lib/Makefile` as the ARCv2 `strcmp`.

## Risks
- Return-value generation and NUL-byte isolation are subtle, particularly across endianness.
- Only the first string is explicitly used for NUL detection in the word loop, so correctness depends on paired-word comparison ordering.

## Test/Build Signals
- Runtime tests should cover equal strings, early differences, prefixes, and unaligned inputs.
- Build signal is ARCv2 assembly success.

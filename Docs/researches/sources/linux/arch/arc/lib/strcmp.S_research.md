# Research: sources/linux/arch/arc/lib/strcmp.S

## Purpose
Implements `strcmp()` for ARC700/ARCompact with a word-at-a-time fast path and bytewise fallback.

## Important APIs/Data Structures
- Exports `strcmp`.
- Uses replicated-byte constants and endian-specific first-difference extraction logic.

## Control Flow
- If pointers are misaligned, it scans bytewise.
- Otherwise it loops on aligned word loads, first checking for NUL in the current word and then for inequality.
- On mismatch or NUL detection, it isolates the first relevant byte and computes the standard `strcmp` ordering result.

## Dependencies
- Selected for `CONFIG_ISA_ARCOMPACT`.
- Contains separate little-endian and big-endian result-reconstruction paths.

## Integration Points
- Provides generic `strcmp()` semantics for ARC700-class kernels.

## Risks
- The big-endian zero-detection compensation logic is especially delicate.
- Small maintenance changes can disturb carefully scheduled loads and branch timing.

## Test/Build Signals
- Runtime tests should cover equal strings, NUL inside the first compared word, and mismatch positions under both endianness modes.
- Build signal is successful ARCompact assembly.

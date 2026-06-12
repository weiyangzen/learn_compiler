# Research: sources/linux/arch/x86/lib/hweight.S

## Purpose
Implements software population-count helpers for 32-bit and 64-bit integers using arithmetic bit-twiddling sequences instead of specialized CPU instructions.

## Important APIs/Data Structures
- Exports `__sw_hweight32` and, on 64-bit builds, `__sw_hweight64`.
- Uses classic masks `0x5555...`, `0x3333...`, `0x0f0f...`, and multiply-by-ones reduction.

## Control Flow
- Each routine repeatedly folds adjacent bit groups into partial counts, then multiplies by a byte-summing constant and shifts to obtain the final population count.
- Register save/restore logic is minimal and tailored to the architecture width.

## Dependencies
- Includes export/linkage/objtool support and `asm/asm.h`.

## Integration Points
- Supplies software fallbacks for hweight helpers when the compiler or CPU path does not use POPCNT-style instructions.
- Exported for generic kernel users.

## Risks
- Arithmetic identities are compact but unforgiving; an incorrect mask or shift silently corrupts counts.
- 64-bit variant exists only on 64-bit builds, so callers on 32-bit rely on inline composition instead.

## Test/Build Signals
- Exported symbols and broad use in bit-manipulation code provide runtime coverage.
- Build validation is straightforward assembly/link success.

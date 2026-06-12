# Research: sources/linux/arch/x86/lib/memmove_32.S

## Purpose
Implements 32-bit x86 `memmove`, handling overlapping regions with a mixture of `movs` fast paths and register-unrolled small/unaligned copies.

## Important APIs/Data Structures
- Exports `memmove`.
- Assumes the x86 `-mregparm=3` calling convention: destination in `%eax`, source in `%edx`, size in `%ecx`.

## Control Flow
- Saves all callee-saved registers plus the original destination for the return value.
- Chooses forward or backward copy based on source/destination ordering and overlap.
- For large aligned copies it uses `rep movsl` forward or backward; otherwise it copies 16-byte blocks with general registers and then specialized 8/4/2/1-byte tails.

## Dependencies
- Includes export and linkage headers.
- Depends on 32-bit x86 register calling conventions documented in the comments.

## Integration Points
- Built in 32-bit x86 library selection.
- Complements `memcpy_32.c` and 64-bit string helpers as the architecture-specific out-of-line memory-move routine.

## Risks
- Overlap correctness depends on exact forward/backward boundary logic.
- Register-heavy handwritten assembly is sensitive to ABI, especially because it preserves the regparm return convention manually.

## Test/Build Signals
- Exported symbol and broad use provide runtime coverage.
- Correct behavior on overlapping ranges is the key functional validation.

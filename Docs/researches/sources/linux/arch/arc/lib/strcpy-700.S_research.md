# Research: sources/linux/arch/arc/lib/strcpy-700.S

## Purpose
Implements `strcpy()` optimized for ARC700, using aligned word copying with embedded NUL detection when possible.

## Important APIs/Data Structures
- Exports `strcpy`.
- Maintains the destination return pointer in `r10` and uses replicated-byte masks to detect NUL bytes in copied words.

## Control Flow
- If either pointer is misaligned, it immediately falls back to bytewise copying.
- Otherwise it reads words, checks them for embedded NUL bytes, and stores them in 4-byte chunks.
- Once a word containing NUL is found, it shifts out bytes one at a time and stores them until the terminator is written.

## Dependencies
- Tuned for ARC700/ARCompact alignment and scheduling behavior.

## Integration Points
- Built unconditionally by the ARC lib Makefile.
- Serves generic kernel callers expecting standard `strcpy` semantics.

## Risks
- Word-read-ahead and NUL detection are optimized around alignment assumptions.
- As with all `strcpy`, callers must guarantee destination capacity; the routine itself performs no bounds checking.

## Test/Build Signals
- Runtime tests should cover aligned versus unaligned pointers, short strings, and strings whose NUL lands at different byte positions inside a word.
- Build signal is successful ARC assembly and linkage.

# Research: sources/linux/arch/sparc/include/asm/processor.h

## Purpose
The top-level processor-state include that combines VDSO CPU helpers with the SPARC32/SPARC64 task and thread-state definitions.

## Important APIs/Data Structures
- This header is intentionally small; its main API surface is the include path itself plus the guard/selection behavior described above.

## Control Flow
There is no runtime control path in this wrapper. Callers include this header once, the preprocessor selects the architecture-specific subheader through its internal guards, and all operational flow then lives in the chosen 32-bit or 64-bit definitions.

## Dependencies
- Direct includes: `<asm/vdso/processor.h>`, `<asm/processor_64.h>`, `<asm/processor_32.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.

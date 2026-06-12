# Research: sources/linux/arch/sparc/lib/memscan_32.S

## Purpose
Optimized 32-bit SPARC `memscan` implementation, including a dedicated zero-byte scanning helper.

## Important APIs/Data Structures
- Exported entry points: `__memscan_zero`, `__memscan_generic`, and `memscan`.
- Important constants: `LO_MAGIC` and `HI_MAGIC`, used for word-at-a-time zero-byte detection.

## Control Flow
The zero-scan path first byte-aligns the pointer, then scans one word at a time using the classic magic-constant trick to detect whether any byte in the word is zero, and finally checks the candidate bytes individually. The generic `memscan` path is a simpler byte-by-byte loop for arbitrary target bytes.

## Dependencies
Dependencies are `linux/export.h`. Build-visible context: No direct object entry in this Makefile; this is expected for headers or preprocessor-included fragments.

## Integration Points
This is the SPARC32 backend for memory scanning, particularly the common scan-for-zero case.

## Risks
The magic-constant path is compact but brittle: the word test and the final byte-selection logic have to stay paired.

## Test/Build Signals
The source is 138 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.

# Research: sources/linux/arch/sparc/lib/memscan_64.S

## Purpose
Provides SPARC64 assembly implementations for scanning memory for a target byte. `__memscan_zero` is a specialized zero-byte scanner, while `memscan` and `__memscan_generic` implement the generic byte search used by kernel string/memory helpers.

## Important APIs/Data Structures
- Exported symbols: `__memscan_zero`, `__memscan_generic`.
- Public entry points: `memscan`, `__memscan_zero`.
- Constants `HI_MAGIC` and `LO_MAGIC` implement the classic word-at-a-time zero-byte detection pattern.
- Uses ASI `ASI_PL` and `ldxa` for aligned 64-bit loads on sparc64.

## Control Flow
- `__memscan_zero` first rejects non-positive lengths, then byte-walks until the input pointer becomes 8-byte aligned.
- The aligned fast path loads 64-bit chunks and uses subtract/xor/and tests to detect whether any byte in the word is zero.
- If a candidate word contains a zero byte, a byte-by-byte refinement path identifies the exact position and returns either that address or the end pointer when the range is exhausted.
- `memscan`/`__memscan_generic` use a simple decrementing loop over bytes, returning the matching address or `addr + size` if no match exists.

## Dependencies
- Includes `<linux/export.h>` for symbol export.
- Relies on SPARC64 register conventions, branch delay semantics, and alternate-space loads.

## Integration Points
- Serves the architecture-specific implementation behind generic kernel memory scanning on sparc64.
- Exported helpers can be used by other architecture code or modules expecting optimized scan routines.

## Risks
- Alignment, ASI selection, and branch-delay behavior are architecture-sensitive; small instruction changes can silently corrupt return values.
- The zero-detection trick assumes exact 64-bit arithmetic behavior and is easy to break during maintenance.

## Test/Build Signals
- Assembly compiles as part of the SPARC lib objects and exports two symbols explicitly.
- Presence of both generic and zero-specialized entry points signals call-site selection between common-case zero scans and arbitrary-byte scans.

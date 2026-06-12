# Research: sources/linux/arch/alpha/lib/csum_partial_copy.c

## Purpose
Implements combined copy-and-checksum helpers for Alpha, especially `csum_and_copy_from_user` and `csum_partial_copy_nocheck`, with many alignment-specialized fast paths.

## Important APIs/Data Structures
- Macros wrapping Alpha instructions: `ldq_u`, `stq_u`, `extql`, `extqh`, `mskql`, `mskqh`, `insql`, `insqh`, and `__get_word`.
- Internal checksum helper: `from64to16`.
- Specialized workers: `csum_partial_cfu_aligned`, `csum_partial_cfu_dest_aligned`, `csum_partial_cfu_src_aligned`, `csum_partial_cfu_unaligned`, and shared selector logic in `__csum_and_copy`.
- Exported/public entry points: `csum_and_copy_from_user`, `csum_partial_copy_nocheck`.

## Control Flow
The file picks one of several inner loops based on source and destination alignment. Each inner loop copies data while updating a running 64-bit checksum, using Alpha merge/mask instructions to avoid byte-at-a-time work. User loads are wrapped in fixup-aware `__get_word`; faults cause zero/error-style returns that `csum_and_copy_from_user` translates into `-EFAULT` behavior for callers. At the end the checksum is folded into the expected network representation.

## Dependencies
- Linux types, string, uaccess, and network checksum APIs.
- Alpha inline assembly semantics and exception fixup helpers.

## Integration Points
- Networking code uses these routines when copying packet data while computing checksums.
- Complements `checksum.c` by combining memory movement with checksum accumulation.

## Risks
- The alignment-specialized code is complex and performance-driven; bugs may only appear for specific source/destination offset combinations.
- Fault handling from user memory is embedded in inline assembly, making review and maintenance difficult.
- A zero return from an internal helper may mean either data content or fault semantics depending on context, so higher-level interpretation matters.

## Test/Build Signals
- Build exports `csum_partial_copy_nocheck`.
- Runtime validation is correct checksum values, correct copied payloads, and proper `-EFAULT` handling on bad user buffers.

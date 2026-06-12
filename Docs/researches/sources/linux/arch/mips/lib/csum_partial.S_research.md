# Research: sources/linux/arch/mips/lib/csum_partial.S

## Purpose
- Provides the architecture-optimized MIPS implementation of partial Internet checksums and checksum-plus-copy helpers, including user-copy variants.

## Important APIs/Data Structures
- Exported symbols are `csum_partial`, `__csum_partial_copy_nocheck`, `__csum_partial_copy_to_user`, and `__csum_partial_copy_from_user`.
- The assembly uses large macro families to specialize alignment handling, chunk sizing, exception fixups, and EVA versus legacy user-access modes.

## Control Flow
- `csum_partial` first aligns the source address through byte/halfword/word adjustments, then processes larger chunks with architecture-tuned unrolled loops before folding the checksum result.
- Copy-and-checksum variants compose the same checksum engine with copy logic and exception-table entries so user faults can terminate cleanly.
- Separate EVA entry points are emitted when extended virtual addressing requires dedicated user-access instructions.

## Dependencies
- Depends on MIPS assembly helper macros from `<asm/asm.h>`, register definitions, export support, and exception-table support.
- Build behavior varies with `CONFIG_EVA`, word size, endianness, and doubleword-load availability.

## Integration Points
- Backs the networking stack's checksum paths and user-copy checksum helpers on MIPS when generic C versions are not selected instead.
- Exception-safe copy variants integrate with user memory access semantics rather than being plain memcpy equivalents.

## Risks
- This is performance-critical hand-written assembly with many alignment and fault-handling cases; subtle mistakes produce silent data corruption rather than easy crashes.
- EVA and legacy modes have distinct entry paths, so changes must preserve both instruction sets and exception tables.

## Test/Build Signals
- Build signals are successful assembly for the active ABI/configuration and correct symbol export.
- Runtime validation is correct network checksum behavior and safe fault handling in user-copy checksum paths.

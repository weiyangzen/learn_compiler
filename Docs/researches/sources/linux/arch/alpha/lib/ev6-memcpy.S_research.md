# Research: sources/linux/arch/alpha/lib/ev6-memcpy.S

## Purpose
Implements an EV6-optimized `memcpy` with separate co-aligned and misaligned paths, 64-byte unrolling, and write hints for large aligned copies.

## Important APIs/Data Structures
- Exported symbols: `memcpy` and compatibility alias `__memcpy`.
- Major labels: `$head_align`, `$both_0mod8`, `$single_head_quad`, `$do_unroll`, `$unroll_body`, `$tail_quads`, `$move_a_quad`, `$less_than_8`, `$tail_bytes`, `$misaligned`, `$dest_0mod8`, `$mis_quad`, `$misalign_tail`, `$misalign_byte`, `$nomoredata`.

## Control Flow
The function first returns early on zero/negative length, then checks whether source and destination share alignment. Co-aligned buffers copy bytewise until 8-byte alignment, optionally enter a 64-byte unrolled `wh64` loop, finish any remaining quadwords, and then any final bytes. Misaligned buffers align the destination bytewise and use unaligned loads plus `extql`/`extqh` merges to write aligned quadwords before finishing with byte copies.

## Dependencies
- Linux export support.
- EV6/Alpha instruction set and memory-hint behavior.

## Integration Points
- Provides the main Alpha `memcpy` implementation in EV6-targeted builds.
- Kernel subsystems relying on generic `memcpy` semantics automatically consume this routine.

## Risks
- The unrolled fast path assumes significant hardware behavior and can be fragile.
- Misaligned-copy handling is dense and easy to get subtly wrong.
- Exporting both `memcpy` and `__memcpy` preserves compatibility but doubles the importance of symbol correctness.

## Test/Build Signals
- Build exports `memcpy` and `__memcpy`.
- Runtime validation is correct copying across all alignment/length combinations and expected performance improvements on EV6 hardware.

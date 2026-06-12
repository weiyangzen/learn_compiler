# Research: sources/linux/arch/powerpc/mm/ptdump/ptdump.h

## Purpose
- Defines the small shared data contract between the generic ptdump walker and architecture-specific flag-decoder implementations.
- Centralizes the structures used to describe printable page-table flags and per-level metadata.

## Important APIs/Data Structures
- `struct flag_info` describes one printable flag or value field via bitmask, match value, display strings, and optional value-shift semantics.
- `struct ptdump_pg_level` packages a per-level flag table, level name, entry count, and the aggregate mask built later by `ptdump.c`.
- Declares `extern struct ptdump_pg_level pg_level[5]` and the formatting helper `pt_dump_size()`.

## Control Flow
- There is no runtime logic here; the structures are filled by files like `shared.c`, `8xx.c`, and `book3s64.c`, then consumed by `ptdump.c` and `bats.c`.

## Dependencies
- Depends only on basic Linux type and seq_file definitions.

## Integration Points
- This header is the common vocabulary that allows several architecture-specific decoder files to plug into one generic page-table walker.

## Risks
- Because the interface is so small, any incompatible structural change here would ripple across every ptdump provider and consumer.
- The contract assumes a fixed five-level naming scheme even when some page-table levels are folded, so users must interpret folded levels correctly.

## Test/Build Signals
- Successful compilation of the ptdump objects is the primary signal that this interface remains consistent.
- The absence of logic means there are no direct runtime signals beyond downstream ptdump output making sense.

# Research: sources/linux/arch/powerpc/mm/ptdump/book3s64.c

## Purpose
- Defines Book3S64-specific page-table flag decoding for the generic ptdump walker.
- Encodes how radix/hash-relevant leaf bits such as `_PAGE_PRIVILEGED`, `_PAGE_PTE`, `H_PAGE_HASHPTE`, and hash-specific subfields should be rendered in reports.

## Important APIs/Data Structures
- `flag_array[]` contains Book3S64-specific printable semantics, including read/write/exec, PTE validity, hash HPTE state, and 64K-page hash subfields.
- `pg_level[5]` exports that flag table to `ptdump.c`.

## Control Flow
- This file is entirely static metadata: the generic walker loads `pg_level[level]` from here and groups adjacent entries with matching masked flags.
- Compile-time page-size choice (`CONFIG_PPC_64K_PAGES`) changes which hash-specific bits are printed.

## Dependencies
- Consumed by `ptdump.c` and selected by `ptdump/Makefile` for `CONFIG_PPC_BOOK3S_64`.
- Depends on PowerPC 64-bit page-table bit definitions from `<linux/pgtable.h>`.

## Integration Points
- Provides the architecture decoder that makes the generic kernel page-table dump meaningful on Book3S64.
- Its bit descriptions line up with state also discussed by `hashpagetable.c`, though that file dumps HPTEs directly rather than Linux PTE ranges.

## Risks
- Decoder drift is the main risk: if new PTE bits appear or semantics change, debugfs output can become incomplete or misleading.
- Some entries treat masks as values rather than boolean flags, so an incorrect `is_val` or `shift` setting would silently print wrong numbers.

## Test/Build Signals
- The file has no runtime behavior beyond contributing `pg_level`; successful linkage and sane debugfs output are the practical signals.
- Build selection is explicit under `CONFIG_PPC_BOOK3S_64` in the ptdump Makefile.

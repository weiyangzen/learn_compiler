# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/machtype.c

## Purpose
- Provides Lemote 2F-family fallback machine detection from PMON version strings when `machtype=` is absent.

## Important APIs/Data Structures
- `mach_prom_init_machtype()` checks `arcs_cmdline` for `PMON_VER=LM...` prefixes and maps them to Yeeloong, Fuloong, LynLoong, or NAS machine IDs.
- It also appends a synthesized `machtype=<system type>` token back into `arcs_cmdline` for downstream consumers.

## Control Flow
- The function only runs when common machine-type parsing finds no explicit `machtype=` token; it then selects a board based on PMON string prefixes and mutates the command line.

## Dependencies
- Depends on the weak hook mechanism from `common/machtype.c` and string utilities operating on `arcs_cmdline`.

## Integration Points
- Its result drives board-specific serial, reset, suspend, and EC handling for the unified 2F family kernel image.

## Risks
- Editing `arcs_cmdline` in place assumes spare buffer capacity; future PMON naming changes would also break the heuristic.

## Test/Build Signals
- A good signal is that old PMON firmware still boots into the correct board profile without requiring a manual `machtype=` parameter.

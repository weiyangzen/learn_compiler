# Research: sources/linux/security/landlock/errata.h

## Purpose
Defines the compile-time list of Landlock errata advertised by the running kernel. Errata identify user-visible semantic fixes tied to specific Landlock ABI versions.

## Important APIs and Data Structures
- `struct landlock_erratum` stores ABI version and erratum number.
- `LANDLOCK_ERRATUM(NUMBER)` expands ABI-specific entries.
- `landlock_errata_init[]` conditionally includes `errata/abi-*.h` files using `__has_include`.

## Control Flow
For each ABI number from 1 through 6, the header defines `LANDLOCK_ERRATA_ABI`, includes the corresponding errata file if present, and undefines the macro. `setup.c` later walks the initialized array and sets bits in `landlock_errata`.

## Dependencies
Depends on compiler `__has_include` support for optional errata headers. `setup.c` warns if the compiler lacks it.

## Integration Points
Used only by `setup.c` to compute exported errata state. Individual ABI errata files document the semantic fix and emit `LANDLOCK_ERRATUM(n)` entries.

## Risks
Backport discipline is important: new ABI files and include ranges must be managed so older stable branches can advertise fixes accurately. Duplicate erratum bits trigger warnings in setup.

## Test/Build Signals
Compile with and without individual `errata/abi-*.h` files. Runtime signal is `landlock_errata` containing the expected bitmask for errata whose ABI is not newer than `landlock_abi_version`.

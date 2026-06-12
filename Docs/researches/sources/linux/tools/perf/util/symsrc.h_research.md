# Research: sources/linux/tools/perf/util/symsrc.h

## Purpose
Declares the symbol-source abstraction used while loading symbols from a DSO, debug file, kallsyms-derived file, or reduced fallback provider.

## Important APIs/data structures
Defines `struct symsrc` with source name, fd, `enum dso_binary_type`, and, when libelf is enabled, `Elf *`, ELF header, OPD section metadata, symtab/dynsym section metadata, `adjust_symbols`, and `is_64_bit`.

Declares `symsrc__init`, `symsrc__destroy`, `symsrc__has_symtab`, and `symsrc__possibly_runtime`.

## Control flow
The header has no logic. Full libelf initialization discovers sections and validates build IDs in `symbol-elf.c`; minimal initialization only opens the file and records metadata in `symbol-minimal.c`.

## Dependencies
Includes `dso.h`, boolean/stddef, ELF headers, and optional libelf/gelf headers.

## Integration points
`symbol.c` allocates up to two `symsrc` instances while searching candidate symbol files: one for symbol tables and one for runtime address mapping. `dso__load_sym` consumes both.

## Risks
The meaning of `symsrc__has_symtab` and `symsrc__possibly_runtime` differs sharply between full and minimal builds. Callers must destroy every initialized source and must not assume ELF fields exist when libelf support is disabled.

## Test/build signals
Build matrix should include libelf enabled/disabled. Runtime coverage should check regular DSOs, debug files, `.gnu_debugdata`, runtime-only sources, and failure cleanup.

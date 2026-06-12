# Research: sources/linux/tools/perf/util/syscalltbl.c

## Purpose
Maps syscall numbers to names and names/globs back to syscall numbers for each supported ELF machine architecture.

## Important APIs/data structures
Implements `syscalltbl__name`, `syscalltbl__id`, `syscalltbl__num_idx`, `syscalltbl__id_at_idx`, `syscalltbl__strglobmatch_first`, and `syscalltbl__strglobmatch_next`.

Uses generated `struct syscalltbl` arrays from `trace/beauty/generated/syscalltbl.c`, with `num_to_name`, sorted name indexes, lengths, and `e_machine` identifiers. Internal `struct syscall_cmp_key` supports `bsearch` by name.

## Control flow
`find_table` caches the last architecture table, normalizes `EM_SPARCV9` to `EM_SPARC`, and falls back to an `EM_NONE` table. Number-to-name lookup handles MIPS syscall ABI number prefixes by taking IDs above 1000 modulo 1000. Name-to-ID lookup binary-searches the sorted index array. Glob matching iterates sorted names from a caller-maintained index.

## Dependencies
Depends on the generated syscall table, ELF machine constants, Linux kernel/assert helpers, `strglobmatch`, stdlib, string, and zalloc/compiler headers.

## Integration points
Used by perf trace/beauty and syscall filtering code to present syscall names and resolve user-provided syscall names or globs for the active architecture.

## Risks
Correctness depends on generated table ordering and completeness. `syscalltbl__id_at_idx` asserts index validity rather than returning an error for out-of-range indexes. The static cache is simple global state and not synchronized, though updates are idempotent.

## Test/build signals
Build requires the generated syscall table. Tests should cover each available `e_machine`, SPARCV9 normalization, MIPS high-number masking, unknown names/architectures, index iteration bounds, and glob first/next sequences.

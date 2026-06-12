# Research: sources/linux/tools/perf/util/syscalltbl.h

## Purpose
Declares syscall table lookup helpers for perf.

## Important APIs/data structures
Declares number/name conversion, sorted-index enumeration, and glob iteration functions: `syscalltbl__name`, `syscalltbl__id`, `syscalltbl__num_idx`, `syscalltbl__id_at_idx`, `syscalltbl__strglobmatch_first`, and `syscalltbl__strglobmatch_next`.

## Control flow
No logic is defined in the header. Callers pass an ELF `e_machine` value and either a syscall number, name, glob, or iteration index.

## Dependencies
The header has no includes beyond guards; implementation depends on generated syscall tables and ELF machine constants.

## Integration points
Consumed by perf syscall decoding/filtering code, especially trace/beauty functionality.

## Risks
The API exposes integer architecture IDs without a typed enum, so callers must pass the correct ELF machine constant. Glob iteration depends on the caller preserving and reusing `idx`.

## Test/build signals
Header compilation is lightweight. Functional tests belong with `syscalltbl.c` and should verify lookups and glob iteration across supported generated tables.

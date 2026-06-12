# Research: sources/linux/tools/perf/trace/beauty/syscalltbl.sh

## Purpose
Generates architecture-specific syscall number/name lookup tables for perf.

## Important APIs/Data Structures
Exposes shell functions `build_tables` and `build_outer_table`, and writes C definitions for `struct syscalltbl`, `syscall_num_to_name_*`, `syscall_sorted_names_*`, and `syscalltbls[]`.

## Control Flow
The script validates two arguments, removes the output file, emits common includes and struct definitions, then repeatedly filters syscall table files by ABI, sorts by number for direct lookup, sorts by padded name for name lookup, and emits an outer table guarded by architecture preprocessor conditions.

## Dependencies
Depends on POSIX shell utilities, kernel syscall table files under the supplied tools directory, ELF machine constants, `ARRAY_SIZE`, and `__BITS_PER_LONG`.

## Integration Points
Used by the perf build to produce a generated syscall table header consumed by syscall lookup code.

## Risks
The ABI filters and architecture paths must track kernel table organization. Temporary-file handling uses `/tmp`; interruption could leave temp files despite cleanup in normal flow. Name sorting emulates runtime strcmp and is sensitive to the padding heuristic.

## Test/Build Signals
Build signal is a generated header that compiles for native or `ALL_SYSCALLTBL` builds. Content signal is stable number-to-name and sorted-name arrays for each supported architecture.

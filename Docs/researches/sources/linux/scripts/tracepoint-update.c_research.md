# Research: sources/linux/scripts/tracepoint-update.c

## Purpose
`tracepoint-update.c` scans ELF objects for tracepoint metadata and warns about defined tracepoints that are not referenced by the tracepoint check section.

## Important APIs/Data Structures
Important globals are `check_data_sec` and `tracepoint_data_sec`. `struct elf_tracepoint` holds an ELF header, sorted string pointer array, and count. Helpers include `add_string()`, `make_trace_array()`, `find_event()`, `check_tracepoints()`, `tracepoint_check()`, and `process_tracepoints()`.

## Control Flow
`main()` accepts optional `--module`, maps each ET_REL file with `elf_map()`, and calls `process_tracepoints()`. Section scanning locates `__tracepoint_check` and `__tracepoints_strings`; check strings are collected and sorted; tracepoint strings are then searched with `bsearch`, emitting warnings for missing use. Module mode tolerates absent sections more loosely than vmlinux mode.

## Dependencies
It depends on POSIX APIs, `pthread.h` include availability, `elf-parse.h`, qsort/bsearch, and ELF sections produced by tracepoint instrumentation.

## Integration Points
Kernel build tooling can run it on vmlinux or modules to identify unused tracepoints and validate tracepoint metadata.

## Risks
The global section pointers are not reset inside `process_tracepoints()`, which is worth reviewing if multiple files with different section presence are processed in one invocation. Missing sections are fatal for non-module mode but only warnings or success in module mode.

## Test/Build Signals
Warnings look like `warning: tracepoint '<name>' is unused` and may include the module name. Missing required sections in non-module mode cause nonzero exit.

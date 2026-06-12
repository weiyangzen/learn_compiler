# Research: sources/linux/tools/mm/page_owner_sort.c

## Purpose
`page_owner_sort.c` sorts and aggregates `/sys/kernel/debug/page_owner` dumps. It groups allocation records, filters by pid/tgid/command, culls by selected keys, and emits sorted summaries by count, memory, timestamp, task, stack trace, or allocator type.

## Important APIs/Data Structures
`struct block_list` stores one parsed page-owner block: raw text, task command, stacktrace pointer, timestamp, record count, page count, pid, tgid, and allocator bits. `struct filter_condition` holds selected pid/tgid/command lists; `struct sort_condition` holds comparator function pointers and signs. Regex globals parse order, pid, tgid, comm, and timestamp fields.

## Control Flow
`main()` parses short and long options, configures a single comparator or multi-key `--sort`, opens input/output files, compiles regexes, allocates arrays based on input size, then repeatedly calls `read_block()` and `add_list()`. Records are filtered, parsed, normalized by optionally removing timestamps, sorted by cull keys, merged by equal cull condition, sorted by final sort keys, and written as full blocks or compact cull summaries.

## Dependencies
It depends on libc file I/O, POSIX regex, `getopt_long`, and Linux integer types. The input format is the kernel debugfs `page_owner` text format with fields such as `order`, `pid`, `tgid`, command in parentheses, and `ts ... ns`.

## Integration Points
The tool is built by `tools/mm/Makefile` and complements kernel page-owner documentation. It consumes a saved debugfs dump rather than reading debugfs directly, which lets users capture once and re-sort repeatedly.

## Risks
Parsing is regex- and format-sensitive. `max_size = st.st_size / 100` is a heuristic that can under-allocate for many small records. Some allocations inside records are not freed individually before exit, which is acceptable for a short-lived tool but relevant for library reuse. Invalid or missing fields can return sentinel values and affect grouping.

## Test/Build Signals
Build signal is `make -C tools/mm page_owner_sort`. Runtime validation can use a captured `page_owner` file and compare outputs from default sort, `-m`, `--pid`, `--cull stacktrace,pid`, and `--sort -allocator,-pid` for sensible grouping.

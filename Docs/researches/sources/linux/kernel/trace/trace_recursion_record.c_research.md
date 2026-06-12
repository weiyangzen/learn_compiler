# Research: sources/linux/kernel/trace/trace_recursion_record.c

## Purpose
`trace_recursion_record.c` records ftrace callbacks that trigger recursion detection and exposes the recorded caller/function pairs through tracefs. It is diagnostic infrastructure for identifying functions that recurse into ftrace unexpectedly.

## Important APIs/Data Structures
- `struct recursed_functions` stores an `ip` and `parent_ip`.
- `recursed_functions[]`, `nr_records`, and `cached_function` hold the bounded global record set.
- `ftrace_record_recursion()` is the exported writer called by ftrace recursion detection.
- Seq-file callbacks render records with symbol names using a temporary `trace_seq`.
- `recursed_functions_fops` backs the `recursed_functions` tracefs file.

## Control Flow
- Writers avoid duplicate records by checking the last cached function, scanning existing entries, then inserting with `cmpxchg()`.
- Clearing sets `nr_records` to `-1`, zeros the array, then restores the count to stop concurrent recorders from adding during truncation.
- Readers lock `recursed_function_lock`, allocate a `trace_seq`, iterate up to `nr_records`, print `parent_ip: ip`, and free the sequence on stop.
- Opening the file with write and `O_TRUNC` clears existing records.

## Dependencies
- Uses ftrace, kallsyms symbol formatting via `trace_seq_print_sym()`, tracefs file creation, seq_file, atomics, and memory barriers.
- Created at `fs_initcall()` with `trace_create_file()`.

## Integration Points
- Exported as `ftrace_record_recursion()` for ftrace core or modules.
- Visible to users as a tracefs diagnostic file named `recursed_functions`.

## Risks
- Recording is intentionally racy to avoid making recursion handling heavier; duplicate or missing entries are possible under contention.
- The fixed array size is controlled by `CONFIG_FTRACE_RECORD_RECURSION_SIZE`; excess unique recursion sites are dropped.
- The global temporary `tseq` is protected by the reader mutex but must remain paired with seq iteration stop.

## Test/Build Signals
- Build requires ftrace and tracefs support for this diagnostic file.
- Runtime validation is truncating and reading `recursed_functions` after forcing or observing ftrace recursion reports.

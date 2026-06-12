# Research: sources/linux/kernel/trace/trace_kdb.c

## Purpose

This file adds a KDB command, `ftdump`, that dumps the ftrace ring buffer from the kernel debugger. It gives debugger users a safe way to inspect trace history, optionally skipping entries or selecting a CPU.

## Important APIs and Data Structures

- Static `trace_iterator iter` holds the global iterator used during KDB dumping.
- `buffer_iter[CONFIG_NR_CPUS]` stores per-CPU ring-buffer iterators while the dump is active.
- `ftrace_dump_buf()` initializes ring-buffer reads, prints formatted trace lines through the trace output layer, handles skip counts, and cleans up iterators.
- `kdb_ftdump()` parses KDB arguments, disables tracing while dumping, converts negative skips into "last N entries" semantics, and invokes `ftrace_dump_buf()`.
- `ftdump_cmd` is the `kdbtab_t` command descriptor registered with KDB.

## Control Flow

`late_initcall(kdb_ftrace_register)` registers `ftdump`. When invoked, `kdb_ftdump()` accepts up to two arguments: a skip count and an optional CPU number. It increments `kdb_trap_printk`, initializes the global trace iterator, disables the active tracer, normalizes negative skip counts with `trace_total_entries*()`, and calls `ftrace_dump_buf()`. The dump function disables user-object symbol lookup, starts ring-buffer iterators for either all tracing CPUs or a single CPU, walks entries via `trace_find_next_entry_inc()`, prints each unskipped entry with `print_trace_line()` and `trace_printk_seq()`, stops on KDB interrupt, restores trace flags, and finishes all per-CPU read iterators.

## Dependencies

The file depends on `linux/kgdb.h`, `linux/kdb.h`, `linux/ftrace.h`, trace core iterator helpers from `trace.h`, and trace rendering helpers from `trace_output.h`. It assumes KDB is present and that the global trace array can be initialized with `trace_init_global_iter()`.

## Integration Points

The main integration point is KDB command registration through `kdb_register()`. Trace integration occurs through the global trace iterator, ring-buffer read iterators, trace formatting, and temporary tracing disable/enable calls. The command honors `KDB_FLAG(CMD_INTERRUPT)` so debugger users can abort long dumps.

## Risks

- `iter` and `buffer_iter` are static globals, so concurrent KDB use would need to remain serialized by KDB itself.
- Dumping all CPUs from a large trace buffer can be slow in debugger context; interrupt handling is essential.
- The command temporarily masks `TRACE_ITER(SYM_USEROBJ)` to avoid user-memory access in panic/debugger contexts; restoring flags is required for normal trace behavior after the dump.

## Test and Build Signals

Build requires KDB/KGDB and ftrace support. Runtime validation is via the KDB `ftdump`, `ftdump N`, and `ftdump -N [cpu]` command forms. Useful signals are correctly formatted trace lines, `(ftrace buffer empty)` on empty buffers, valid single-CPU filtering, and successful restoration of tracing after the command exits.

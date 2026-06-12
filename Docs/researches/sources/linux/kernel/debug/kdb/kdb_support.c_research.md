# Research: sources/linux/kernel/debug/kdb/kdb_support.c

## Purpose
`kdb_support.c` provides KDB utility functions for symbol lookup/completion, symbol printing, safe kernel and physical memory access, string duplication, and task-state filtering. These helpers support the command parser and built-in inspection commands.

## Important APIs and Data Structures
- `kdbgetsymval()` resolves a symbol name to an address.
- `kdbnearsym()` resolves an address to the nearest kallsyms symbol and module context using a static symbol buffer.
- `kallsyms_symbol_complete()` and `kallsyms_symbol_next()` implement tab completion and match iteration.
- `kdb_symbol_print()` prints addresses with optional symbol, size, punctuation, and module information.
- `kdb_getarea_size()`, `kdb_putarea_size()`, `kdb_getphysword()`, `kdb_getword()`, and `kdb_putword()` safely read/write inspected memory widths.
- `kdb_task_state_char()` and `kdb_task_state()` convert scheduler state into KDB task filters.

## Control Flow
Symbol helpers use kallsyms lookup or iteration, zero-fill result structures before lookup, and update caller buffers for completion. Memory helpers use no-fault copy APIs for virtual addresses and `pfn_valid()`, `pfn_to_page()`, and `kmap_local_page()` for physical reads. Word accessors dispatch by byte width and report `KDB_BADWIDTH` for invalid sizes. Task-state helpers convert idle tasks and sleeping kernel threads into KDB-specific state characters, then match against masks or default filters.

## Dependencies
This file depends on kallsyms walking, no-fault kernel copy APIs, highmem mapping, page/PFN validation, task and scheduler state helpers, KGDB CPU state, and KDB output/state macros from `kdb_private.h`.

## Integration Points
`kdb_main.c` uses these helpers for address parsing, memory display/modification, task listing, and symbol output. `kdb_io.c` uses symbol completion helpers for tab completion. The functions are also exported where KDB extensions may need symbol or memory access.

## Risks
`kdbnearsym()` uses a static name buffer and relies on KDB's single-master execution model; recursive traps can garble displayed symbols. Memory reads and writes are intentionally invasive and depend on no-fault helpers to avoid crashing already broken systems. Physical reads do not support arbitrary cross-page spans as a single operation because each word is copied from one mapped page.

## Test/Build Signals
Runtime signals include tab completion, resolving symbols and nearby addresses, memory display with different widths, physical memory display, memory writes, task listing filters, and invalid-address suppression behavior. Compile coverage requires KDB and kallsyms support.

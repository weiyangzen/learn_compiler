# Research: sources/linux/lib/extable.c

## Purpose

`extable.c` sorts, trims, and searches kernel exception tables so faulting instruction addresses can be mapped to fixup entries.

## Important APIs and Data Structures

- `struct exception_table_entry` is the sorted record type.
- `ex_to_insn()` resolves an entry's instruction address, including relative-entry encodings.
- `sort_extable()` sorts an exception table by instruction address.
- `trim_init_extable()` removes module exception entries that point into module init text.
- `search_extable()` performs binary search for a faulting instruction.

## Control Flow

Sorting compares resolved instruction addresses and uses a relative-entry-aware swap function when `ARCH_HAS_RELATIVE_EXTABLE` is enabled. Module trimming assumes sorted order, then drops init-text entries from the beginning and end of the table. Searching uses `bsearch()` with the same resolved-address comparison and returns the matching entry or `NULL`.

## Dependencies

The file depends on generic `sort()` and `bsearch()`, module metadata helpers such as `within_module_init()`, architecture exception-table layout definitions, and optional `swap_ex_entry_fixup` architecture hooks.

## Integration Points

Core exception handling searches sorted tables when resolving recoverable faults. Module loading can sort module exception tables and trim init-only entries after initialization.

## Risks

Binary search requires tables to be sorted with the same comparison logic. Relative exception table swapping must adjust offsets correctly or fixup entries will point to the wrong locations. `trim_init_extable()` depends on sorted order to remove only prefix/suffix init entries.

## Test and Build Signals

Signals include sorted order after `sort_extable()`, successful lookups for present instruction addresses, `NULL` for absent addresses, correct behavior under `ARCH_HAS_RELATIVE_EXTABLE`, and module unload/init cleanup scenarios where init extable entries are trimmed.

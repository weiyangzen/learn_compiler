# Research: sources/linux/arch/s390/kernel/debug.c

## Purpose
This file implements the s390 debug feature (`s390dbf`): an in-kernel ring-buffer logging facility with debugfs views, sysctl controls, binary/text formatting, snapshots, and special “sprintf” event encoding.

## Important APIs/data structures
Core structures are `debug_info_t` (from the header), `debug_entry_t`, `file_private_info_t`, and `debug_sprintf_entry_t`. Major exported APIs include `debug_register_mode()`, `debug_register()`, `debug_register_static()`, `debug_unregister()`, `debug_set_level()`, `debug_event_common()`, `debug_exception_common()`, `__debug_sprintf_event()`, `__debug_sprintf_exception()`, `debug_register_view()`, `debug_unregister_view()`, `debug_dump()`, `debug_stop_all()`, `debug_set_critical()`, `debug_dflt_header_fn()`, and `debug_sprintf_format_fn()`. Built-in views are `debug_hex_ascii_view`, `debug_sprintf_view`, and the internal `level`, `pages`, and `flush` controls.

## Control flow
Initialization in `debug_init()` registers the `s390dbf` sysctl table and creates the root debugfs directory. Debug areas are allocated as ring-buffer pages grouped into areas via `debug_info_alloc()` and `debug_areas_alloc()`. Registration installs default control views and linked-list bookkeeping. Writers call one of the event/exception helpers, which acquire the raw spinlock, copy payload data into the current active entry, timestamp it with `store_tod_clock_ext()`, record CPU/caller metadata, and advance through entries and possibly areas. Readers opening a debugfs file receive a snapshot copy of the selected debug area, then `debug_output()` walks entries through view-specific prolog/header/format callbacks. Control views mutate level, page count, or flush state through write handlers.

## Dependencies
It depends on debugfs, sysctl, slab allocation, raw spinlocks, s390 TOD clock helpers, and the `asm/debug.h` type/macro layer. It also uses generic uaccess and formatting helpers heavily.

## Integration points
This is shared infrastructure used by many s390 subsystems, including the certificate-store code in this work item. It integrates with debugfs for user-visible views and with sysctl for global `debug_active`/`debug_stoppable` state.

## Risks
This subsystem balances concurrency, snapshot consistency, and crash-time usability. Risks include ring-buffer corruption under lock misuse, snapshot races if structure sizes change mid-copy, and deadlocks during crash handling, which is why `debug_critical` switches writers to trylock behavior. The `sprintf` view also stores raw format-string pointers, so readers rely on those pointers remaining valid.

## Test/build signals
There are no dedicated tests in the file. Runtime signals include working debugfs files, correct level/flush/page controls, and intact log output from subsystems that register debug areas. The postcore initcall and sysctl registration are the main build/runtime bring-up signals.

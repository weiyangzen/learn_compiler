# Research: sources/linux/drivers/acpi/acpica/uttrack.c

## Purpose
This file implements ACPICA's debug-only memory allocation tracking framework. It records each tracked allocation in a global ordered list so ACPICA can detect leaks, double frees, and descriptor misuse with subsystem-specific context.

## Important APIs/Data Structures
The important entry points are `acpi_ut_create_list()`, `acpi_ut_allocate_and_track()`, `acpi_ut_allocate_zeroed_and_track()`, `acpi_ut_free_and_track()`, `acpi_ut_dump_allocation_info()`, and `acpi_ut_dump_allocations()`. The tracked metadata lives in `struct acpi_debug_mem_block`, linked through the global `struct acpi_memory_list` pointed to by `acpi_gbl_global_list`.

## Control Flow
Allocation paths allocate extra header space, fill tracking metadata through `acpi_ut_track_allocation()`, update global allocation counters, and return the user-space portion after the header. Freeing converts the user pointer back to its header, decrements totals, unlinks the block through `acpi_ut_remove_allocation()`, poisons the user area with `0xEA`, and frees the full debug block. The dump path acquires the memory mutex, walks the outstanding-allocation list, classifies likely descriptor types by size and descriptor tag, and prints filtered leak information.

## Dependencies
This file exists only under `ACPI_DBG_TRACK_ALLOCATIONS`. It depends on ACPICA memory/debug globals, the memory mutex, descriptor-name/type helpers, and safe string copy support for storing module names in headers.

## Integration Points
Tracked allocation wrappers replace raw ACPICA allocation/free helpers in debug builds, so most of the subsystem can be observed through this file without changing caller logic. The dump routines integrate with ACPICA diagnostics to expose leak and misuse information by component and module.

## Risks
Because the tracker uses an intrusive global ordered list, corruption here can break all later tracking output or produce misleading double-free diagnostics. The design is intentionally expensive and debug-oriented, so enabling it in the wrong environment would add lock contention and list-walk overhead.

## Test/Build Signals
The top-level build signal is `ACPI_DBG_TRACK_ALLOCATIONS`. Useful checks include zero-byte allocation handling, duplicate-allocation detection, correct unlinking on free, poisoning of freed payloads, and accurate leak summaries when outstanding tracked allocations remain at shutdown.

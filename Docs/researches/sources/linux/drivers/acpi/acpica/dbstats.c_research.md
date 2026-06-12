# Research: sources/linux/drivers/acpi/acpica/dbstats.c

## Purpose

`dbstats.c` provides AML debugger statistics commands for namespace objects, ACPICA allocator/cache state, miscellaneous subsystem counters, structure sizes, and stack usage. It is a read-only diagnostic module that turns global ACPICA accounting data into formatted reports.

## Important APIs and Data Structures

- `acpi_db_display_statistics`: command entry point that dispatches subcommands such as `ALLOCATIONS`, `OBJECTS`, `MEMORY`, `MISC`, `SIZES`, and `STACK`.
- `acpi_db_count_namespace_objects`, `acpi_db_classify_one_object`, `acpi_db_enumerate_object`: namespace/object counters.
- `acpi_db_list_info`: allocator/cache reporter compiled when `ACPI_DBG_TRACK_ALLOCATIONS` or `ACPI_USE_LOCAL_CACHE` is enabled.
- `acpi_db_stat_types[]`: debugger argument table for statistics subcommands.
- Global counters including `acpi_gbl_num_nodes`, `acpi_gbl_num_objects`, `acpi_gbl_obj_type_count[]`, `acpi_gbl_node_type_count[]`, `acpi_gbl_ps_find_count`, `acpi_gbl_ns_lookup_count`, and mutex usage arrays.
- `struct acpi_memory_list`: allocator/cache descriptor consumed by `acpi_db_list_info`.

## Control Flow

- `acpi_db_display_statistics` uppercases the user argument, maps it through `acpi_db_match_argument`, and switches on the selected statistics category.
- Object statistics reset global counters, walk the namespace via `acpi_ns_walk_namespace`, classify each node, and recursively enumerate attached operand subobjects such as package elements, handlers, and notify lists.
- Memory statistics print allocator and cache data only when the relevant build flags enable tracking support.
- Miscellaneous statistics dump parser lookup counts, namespace lookup counts, and mutex usage counts.
- Size statistics emit `sizeof` reports for internal objects, parse objects, namespace nodes, and state records.
- Stack statistics report pointer deltas between entry and lowest stack markers, but only when `ACPI_DEBUG_OUTPUT` is enabled.

## Dependencies

- Namespace walking: `acpi_ns_walk_namespace`, `acpi_ns_get_attached_object`, `acpi_ns_get_secondary_object`.
- Debug allocation/cache services: `acpi_db_get_cache_info`, `acpi_ut_dump_allocation_info`.
- Global subsystem accounting variables exported by core ACPICA components.
- Shared debugger helper `acpi_db_match_argument`.

## Integration Points

- Invoked by the debugger command parser as the backend for statistics subcommands.
- Object classification reflects structures created by namespace loading, field creation, method execution, and event/handler installation across the ACPICA core.
- Memory/cache views integrate with allocator debugging infrastructure rather than with runtime AML semantics directly.

## Risks

- Recursive enumeration is intentionally debugger-oriented and may double-count or represent composite objects in a way that differs from stricter ownership accounting.
- Many branches are compile-time dependent; unsupported configurations simply print less data, which can confuse users expecting full allocator or stack visibility.
- Statistics are snapshots of mutable global state and can be stale or racy in heavily concurrent environments.

## Test and Build Signals

- `ACPI_DBG_TRACK_ALLOCATIONS`, `ACPI_USE_LOCAL_CACHE`, and `ACPI_DEBUG_OUTPUT` materially change what this file can report.
- The most concrete runtime signals are printed totals for namespace nodes/objects, allocator/cache counters, and structure sizes.
- There are no direct tests here; usefulness depends on ACPICA being built with the relevant debug accounting hooks.

# Research: sources/linux/drivers/acpi/acpica/utalloc.c

## Purpose
`utalloc.c` handles subsystem-local allocation helpers, cache creation/deletion, and `struct acpi_buffer` validation/initialization. It centralizes common buffer semantics used by ACPICA interfaces.

## Important APIs/data structures
- `acpi_os_allocate_zeroed()` is the default zeroing allocator when `USE_NATIVE_ALLOCATE_ZEROED` is not supplied.
- `acpi_ut_create_caches()` creates ACPICA object caches for namespace nodes, states, parse nodes, extended parse nodes, operands, and optional compiler/debug caches.
- `acpi_ut_delete_caches()` tears those caches down and optionally dumps final memory statistics.
- `acpi_ut_validate_buffer()` checks pointer/length combinations for `struct acpi_buffer`.
- `acpi_ut_initialize_buffer()` implements ACPICA buffer conventions such as `ACPI_NO_BUFFER`, `ACPI_ALLOCATE_BUFFER`, and `ACPI_ALLOCATE_LOCAL_BUFFER`.

## Control flow
Cache creation is straightforward: create each cache in sequence and stop on first failure. Optional sections are compiled under `ACPI_ASL_COMPILER` and `ACPI_DBG_TRACK_ALLOCATIONS`. Deletion mirrors creation order, nulling the global cache pointers and optionally dumping tracked allocations before freeing debug lists.

Buffer handling is where most API semantics live. `acpi_ut_validate_buffer()` first requires a non-NULL descriptor, then accepts the three special length sentinels, otherwise requiring a non-NULL data pointer. `acpi_ut_initialize_buffer()` converts the caller's input length into an output `required_length`, allocates when directed, checks existing-buffer capacity otherwise, and always zeroes the resulting buffer.

## Dependencies
- Depends on OSL allocation/cache primitives: `acpi_os_allocate()`, `acpi_os_create_cache()`, `acpi_os_delete_cache()`, and `acpi_os_free()`.
- Uses many globals declared elsewhere, including the cache pointers and optional debug allocation lists.
- Debug-only paths call `acpi_db_display_statistics()` and `acpi_ut_dump_allocations()`.

## Integration points
This file is used very broadly. Cache initialization is part of `acpi_ut_init_globals()`. Buffer initialization underpins many ACPICA interfaces that return variable-sized results to callers. The distinction between externally freed buffers and internally tracked local buffers is especially important for API consumers.

## Risks
- `acpi_ut_initialize_buffer()` intentionally bypasses internal tracking for `ACPI_ALLOCATE_BUFFER` by calling `acpi_os_allocate()` directly; callers must free that buffer with the matching OSL free path.
- Partial cache creation failure does not roll back already-created caches in this function; higher-level init code must decide whether and when to clean up.
- The buffer API relies on sentinel lengths rather than richer types, so caller misuse can easily produce overflow or lifetime bugs.

## Test/build signals
No tests are embedded. Good runtime signals are `AE_BUFFER_OVERFLOW`, `AE_BAD_PARAMETER`, and `AE_NO_MEMORY` from the buffer helpers, plus visible cache-creation failures during global initialization. Compile-time feature gates (`ACPI_ASL_COMPILER`, `ACPI_DBG_TRACK_ALLOCATIONS`, `USE_NATIVE_ALLOCATE_ZEROED`) materially change behavior.

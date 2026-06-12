# Research: sources/linux/drivers/acpi/acpica/utaddress.c

## Purpose
`utaddress.c` tracks operation-region address ranges for overlap detection. It gives ACPICA a global view of permanent SystemMemory and SystemIO OpRegion spans so later accesses can be checked against AML-declared regions.

## Important APIs/data structures
- `acpi_ut_add_address_range()` allocates and prepends a `struct acpi_address_range` to the per-space list.
- `acpi_ut_remove_address_range()` removes the entry for a namespace node from the selected list.
- `acpi_ut_check_address_range()` scans for overlaps and optionally emits warnings with the conflicting region pathname.
- `acpi_ut_delete_address_lists()` frees all range lists during shutdown.
- Main global structure is `acpi_gbl_address_range_list[space_id]`.

## Control flow
All public operations first filter to `ACPI_ADR_SPACE_SYSTEM_MEMORY` and `ACPI_ADR_SPACE_SYSTEM_IO`; all other space IDs are ignored. Addition computes inclusive `start_address` and `end_address`, links the new node at the list head, and logs the range. Removal performs a linear search by `region_node`, updates predecessor pointers, logs, and frees the node.

Conflict checking computes the candidate end address and then tests all four practical overlap cases with one interval-intersection condition: `(address <= range_end && end_address >= range_start)`. If `warn` is set, the code obtains a normalized namespace pathname, emits a warning including both ranges and the region name, then frees the temporary pathname.

## Dependencies
- Namespace helpers `acpi_ut_get_node_name()` and `acpi_ns_get_normalized_pathname()`.
- Utility decoder `acpi_ut_get_region_name()`.
- Global lists initialized in `utinit.c`.
- The source comments assume namespace locking is handled by callers.

## Integration points
This file integrates with region-object lifecycle code, especially deletion in `utdelete.c` and region evaluation/creation elsewhere in ACPICA. Its warnings help detect firmware that maps AML OpRegions over addresses later touched by ACPICA or host code.

## Risks
- Only memory and I/O spaces are tracked; overlaps in other address spaces are intentionally invisible here.
- The lists are linear and global, so heavy region churn would scale poorly, though ACPICA likely expects modest counts.
- Overlap checking assumes callers already hold the namespace lock; misuse could create races or stale entries.
- `end_address = address + length - 1` can underflow if a zero-length range were ever passed in; the source does not add a local zero-length guard.

## Test/build signals
There are no tests in the file. Runtime evidence comes from debug prints on add/remove and optional warning messages on overlap. Shutdown correctness is signaled by `acpi_ut_delete_address_lists()` clearing all heads to `NULL`.

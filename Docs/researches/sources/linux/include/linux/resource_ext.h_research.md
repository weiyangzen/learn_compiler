# Research: sources/linux/include/linux/resource_ext.h

## Purpose
This header defines extended resource-list helpers used by bridge-like subsystems such as ACPI, PNP, and PCI host bridge code. It models translated resource windows and list entries with allocation/free helpers.

## Important APIs/data structures
`struct resource_win` pairs a master-space `struct resource` with a translation offset. `struct resource_entry` stores list linkage, a resource pointer, offset, and embedded default storage `__res`. APIs include `resource_list_create_entry`, `resource_list_free`, add/del/free/destroy inline helpers, iteration macros, and `resource_list_first_type`.

## Control flow
Consumers create entries, add them to a list head, iterate with the provided macros, optionally search by `resource_type`, and destroy/free entries during cleanup. The inline helpers are thin list and `kfree` wrappers.

## Dependencies
It includes types, list, ioport resource definitions, and slab allocation. It depends on `resource_type()` from resource/ioport infrastructure.

## Integration points
It integrates firmware resource parsing with kernel resource management, especially for host bridges that translate child bus addresses to CPU/master addresses.

## Risks
List ownership is explicit: deleting without freeing leaks, freeing without deleting corrupts lists, and external `res` pointers must outlive entries unless using embedded storage. Offset semantics must be applied consistently by callers.

## Test/build signals
Signals include builds of ACPI/PNP/PCI host bridge users, resource-list allocation/free leak checks, iteration/search tests, and address translation validation for bridge windows.

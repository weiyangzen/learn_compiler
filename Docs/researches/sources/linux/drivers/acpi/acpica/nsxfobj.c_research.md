# Research: sources/linux/drivers/acpi/acpica/nsxfobj.c

## Purpose
`nsxfobj.c` provides a very small public API surface for generic namespace-object queries: get an object’s type, find its parent, and iterate to the next object of a requested type within a scope.

## Important APIs/Data Structures
- `acpi_get_type()` returns the `acpi_object_type` for an `acpi_handle`.
- `acpi_get_parent()` returns the parent handle for a given object handle.
- `acpi_get_next_object()` iterates over peers/children of a parent scope using `acpi_ns_get_next_node_typed()`.
- All three routines convert public `acpi_handle` values back into `struct acpi_namespace_node *` through `acpi_ns_validate_handle()`.

## Control Flow
- Each API validates output arguments up front and special-cases `ACPI_ROOT_OBJECT`.
- The code acquires the namespace mutex, validates the handle(s), performs one direct namespace-node query, stores the result back into the caller’s output location, and releases the mutex.
- `acpi_get_next_object()` has two modes: if `child` is `NULL`, it starts from the beginning of `parent`’s scope; otherwise it ignores `parent` and finds the next peer after `child`.

## Dependencies
- Depends on `acnamesp.h` for node validation and typed iteration.
- Uses the namespace mutex from `accommon.h`.
- Relies on ACPICA’s convention that handles are namespace-node pointers.

## Integration Points
- These wrappers expose basic namespace topology to external drivers and ACPICA clients without requiring them to understand namespace internals.
- `acpi_get_next_object()` is the public iteration companion to internal namespace walk/peer traversal helpers.

## Risks
- The implementation is simple, but the handle model is pointer-based, so stale handles remain the principal hazard.
- The root-object special cases differ across APIs (`AE_OK`, `AE_NULL_ENTRY`, or type `ANY`), so callers must know the contract they are invoking.
- Iteration semantics depend on correct use of `parent` versus `child`; misuse can skip or restart traversal unexpectedly.

## Test/Build Signals
- Every function is exported with `ACPI_EXPORT_SYMBOL(...)`, signaling stable ABI-like expectations.
- Runtime behavior is mostly expressed through parameter validation and mutex acquisition failures.
- There is no internal test harness; these APIs are typically exercised by external ACPICA consumers and namespace iteration code.

# Research: sources/linux/drivers/acpi/acpica/nsxfeval.c

## Purpose
`nsxfeval.c` is the public namespace-evaluation interface layer. It turns external API calls into internal ACPICA evaluation requests, converts argument and return objects between external and internal representations, exposes namespace walking and device enumeration, and manages arbitrary caller data attached to namespace nodes.

## Important APIs/Data Structures
- `acpi_evaluate_object_typed()` and `acpi_evaluate_object()` are the central exported evaluation interfaces.
- `struct acpi_evaluate_info` is the file’s main control block; it carries the prefix node, relative pathname, internal parameter list, target node/object, return object, and flags through evaluation.
- `acpi_ns_resolve_references()` dereferences top-level `Index` and `RefOf` results into concrete operand objects before externalization.
- `acpi_walk_namespace()` wraps the generic walker with public locking and read-lock acquisition.
- `acpi_get_devices()` plus `acpi_ns_get_device_callback()` implement HID-filtered device enumeration.
- `acpi_attach_data()`, `acpi_detach_data()`, `acpi_get_data_full()`, and `acpi_get_data()` provide per-node opaque data attachment keyed by handler function.

## Control Flow
- Evaluation allocates and fills an `acpi_evaluate_info`, validates the incoming handle/path combination, converts each external argument object into an internal operand object list, and delegates execution to `acpi_ns_evaluate()`.
- If a return buffer was requested, the code rejects named-descriptor results, dereferences eligible references, computes the external object size, allocates or validates the caller buffer, and copies the internal object out as a public `union acpi_object`.
- Cleanup removes the internal return object under interpreter lock and frees the temporary internal argument list even on failure.
- Namespace walking and device enumeration acquire the namespace read lock and mutex, validate the start handle, and then delegate to `acpi_ns_walk_namespace()`.
- Data-attachment APIs are thin locked wrappers over namespace-node attachment helpers.

## Dependencies
- Includes `acnamesp.h` and `acinterp.h`, and depends on `acpi_ns_evaluate()`, interpreter enter/exit helpers, object conversion helpers, and namespace read/write synchronization.
- Uses `acpi_get_handle()` from `nsxfname.c` when a path must be resolved before type-checked evaluation.
- Relies on `acpi_ns_attach_data()`, `acpi_ns_detach_data()`, and `acpi_ns_get_attached_data()` for opaque data storage.

## Integration Points
- This file is the main boundary between kernel/driver callers and ACPICA’s internal method execution machinery.
- It connects namespace walking infrastructure to public enumeration APIs and bridges object conversion between internal operand objects and exported ACPI object unions.
- Device discovery relies on `_HID` matching through `acpi_ut_execute_HID()` and callback-based iteration over `ACPI_TYPE_DEVICE`.

## Risks
- Argument conversion and return-object externalization are allocation-heavy and must unwind correctly on all error paths.
- `acpi_ns_resolve_references()` only dereferences top-level `Index`/`RefOf` results, not nested references inside packages, so some internal shapes still cannot be exported cleanly.
- API semantics differ for buffer allocation modes such as `ACPI_ALLOCATE_BUFFER`, and the typed wrapper has to free mismatched results carefully.
- The mix of namespace mutexes, namespace read locks, and interpreter locks makes misuse at call sites expensive to debug.

## Test/Build Signals
- `EXPORT_ACPI_INTERFACES` and multiple `ACPI_EXPORT_SYMBOL(...)` declarations mark this as stable public ACPICA surface area.
- Rich debug/error reporting around type mismatches, buffer sizing, and evaluation failures provides the main runtime test signal.
- There is no dedicated unit-test logic in the file; practical coverage comes from method evaluation, device enumeration, and driver data-attachment users.

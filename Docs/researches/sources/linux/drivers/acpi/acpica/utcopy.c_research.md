# Research: sources/linux/drivers/acpi/acpica/utcopy.c

## Purpose
`utcopy.c` translates ACPI objects between ACPICA's internal operand-object model and the external `union acpi_object` API model, and also supports deep copies between internal objects. It is a central marshaling layer for ACPICA method evaluation and public object-return APIs.

## Important APIs/data structures
- Internal-to-external: `acpi_ut_copy_iobject_to_eobject()`, `acpi_ut_copy_isimple_to_esimple()`, `acpi_ut_copy_ipackage_to_epackage()`, `acpi_ut_copy_ielement_to_eelement()`.
- External-to-internal: `acpi_ut_copy_eobject_to_iobject()`, `acpi_ut_copy_esimple_to_isimple()`, `acpi_ut_copy_epackage_to_ipackage()`.
- Internal-to-internal deep copy: `acpi_ut_copy_iobject_to_iobject()`, `acpi_ut_copy_simple_object()`, `acpi_ut_copy_ipackage_to_ipackage()`, `acpi_ut_copy_ielement_to_ielement()`.
- Key data structures are `union acpi_operand_object`, `union acpi_object`, and the package-walk context `struct acpi_pkg_info`.

## Control flow
The file separates simple objects from packages. Simple object copy handles strings, buffers, integers, references, processor objects, and power resources directly. Package copy uses `acpi_ut_walk_package_tree()` with per-element callbacks so nested packages can be copied without each caller reinventing traversal.

For API return conversion, `acpi_ut_copy_iobject_to_eobject()` decides between package and non-package paths. The external representation stores variable-sized data in caller-provided trailing buffer space, and the helper returns how much space it consumed. For inbound user objects, `acpi_ut_copy_eobject_to_iobject()` recursively builds internal objects, allocating fresh backing storage for string and buffer payloads and marking buffers with `AOPOBJ_DATA_VALID`.

Internal-to-internal copy preserves destination reference count and `next_object` linkage, then duplicates payload storage or OS synchronization primitives when a raw memcpy would be unsafe. Mutexes and events get new OS objects; references and region handlers get additional reference counts.

## Dependencies
- Includes `accommon.h` and `acnamesp.h`.
- Relies on object constructors such as `acpi_ut_create_internal_object()` and `acpi_ut_create_package_object()`.
- Uses package traversal support `acpi_ut_walk_package_tree()`.
- Interacts with namespace typing through `acpi_ns_get_type()` and object-type decoders for diagnostics.
- Uses reference-count helpers `acpi_ut_add_reference()` and `acpi_ut_remove_reference()`.

## Integration points
This file is the conversion boundary between ACPICA internals and callers of public APIs that receive `union acpi_object` buffers. It also supports internal clone operations needed by the interpreter, package handling, and argument/result marshalling.

## Risks
- The API-return path assumes the caller already sized the output buffer correctly, typically through `acpi_ut_get_object_size`; misuse would corrupt the caller's buffer.
- External-to-internal conversion trusts the shape of nested external packages after type checks but does not impose broader semantic validation.
- Internal deep copy must special-case many object types; any newly introduced operand-object flavor that is not mirrored here risks incorrect shallow copies.
- Reference-object handling is subtle: some reference classes propagate references, while table references intentionally do not.

## Test/build signals
No dedicated tests are present. Runtime signals are mostly error returns such as `AE_SUPPORT`, `AE_TYPE`, and `AE_NO_MEMORY`, along with diagnostics for unsupported object types. Package-copy correctness is strongly coupled to `acpi_ut_walk_package_tree()` behavior.

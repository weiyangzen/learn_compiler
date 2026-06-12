# Research: sources/linux/drivers/acpi/acpica/utobject.c

## Purpose
This file manages ACPICA operand object creation, deletion, validation, and size estimation for API-facing object conversion. It is a core object-lifecycle module that bridges cached internal descriptors with higher-level package traversal and external `union acpi_object` sizing.

## Important APIs/Data Structures
Key APIs include `acpi_ut_create_internal_object_dbg()`, `acpi_ut_create_package_object()`, `acpi_ut_create_integer_object()`, `acpi_ut_create_buffer_object()`, `acpi_ut_create_string_object()`, `acpi_ut_allocate_object_desc_dbg()`, `acpi_ut_delete_object_desc()`, and `acpi_ut_get_object_size()`. The code centers on `union acpi_operand_object`, sometimes chained to a secondary `ACPI_TYPE_LOCAL_EXTRA` object for region/buffer-field/bank-field cases, and uses `struct acpi_pkg_info` with package-state walking for package size calculation.

## Control Flow
Creation paths allocate operand descriptors from the global operand cache, stamp descriptor/type/reference-count fields, and allocate payload storage for packages, buffers, and strings as needed. Deletion validates the descriptor type before returning the object to the cache, while sizing paths distinguish simple objects from packages: simple objects are measured directly by type, and packages are walked recursively through `acpi_ut_walk_package_tree()` to sum nested object space and package headers.

## Dependencies
This file depends on ACPICA object caches, reference-removal helpers, namespace pathname-length helpers for reference objects, generic package-state walking from `utmisc`, and Linux `kmemleak` annotations. It also depends heavily on ACPICA descriptor-type macros and external object layout rules.

## Integration Points
Nearly every ACPICA subsystem that needs operand allocation or external object marshalling depends on this module. The object-size helpers feed public API buffer sizing, the constructors support interpreter/runtime object creation, and the descriptor allocator ties directly into ACPICA's cache strategy.

## Risks
The module is high impact because it defines invariant fields like descriptor type and reference count for internal objects. Mistakes in package sizing or unsupported-type handling could corrupt API buffer calculations, while mistakes in special two-descriptor object setup would break region and field semantics.

## Test/Build Signals
Important signals include successful cached descriptor allocation, correct cleanup on payload-allocation failures, proper null handling for package elements, and accurate size results for strings, buffers, references, and nested packages. Kernel leak detectors and cache-purge paths are also relevant because this file annotates cached objects with `kmemleak_not_leak()`.

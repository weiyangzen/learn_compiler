# Research: sources/linux/drivers/acpi/acpica/nsrepair.c

**Purpose**
This file performs concrete repairs for malformed return objects from predefined methods, converting types, synthesizing missing elements, removing nullable package entries, and wrapping lone objects in packages when firmware under-encodes results.

**Important APIs/Data Structures**
- `acpi_ns_simple_repair(...)`: main repair dispatcher.
- `acpi_ns_repair_null_element(...)`.
- `acpi_ns_remove_null_elements(...)`.
- `acpi_ns_wrap_with_package(...)`.
- Internal `acpi_ns_match_simple_repair(...)` and the `acpi_object_repair_info[]` table for names like `_CRS`, `_DEP`, `_MLS`, `_STR`.
- Uses `struct acpi_evaluate_info` return flags such as `ACPI_OBJECT_REPAIRED` and `ACPI_OBJECT_WRAPPED`.

**Control Flow**
Repair starts by checking name-specific converters from the repair table, then exits early if the return type is already acceptable. For missing required return values it may warn or synthesize null package elements of integer/string/buffer type. For wrong standalone types it tries conversions to any expected type in a fixed order: integer, string, buffer, then package wrapping. Successful repairs replace the old object, preserve reference-count expectations for package elements, and set repair flags. Separate helpers strip NULLs from allowed variable-length package formats and create an outer package around a lone object when firmware should have returned a package-of-objects.

**Dependencies**
Depends on the conversion routines in `nsconvert.c`, predefined metadata semantics, operand-object constructors/reference counting, and return-type state computed in `nspredef.c`.

**Integration Points**
This file is the mutation engine called by predefined return validation. It shapes what downstream ACPICA callers actually receive from non-conformant firmware methods.

**Risks**
Repair code trades strictness for compatibility. Incorrect repairs can silently reinterpret firmware data, especially for resource templates, string path references, and package wrapping.

**Test/Build Signals**
Key scenarios are missing package elements, name-specific conversions (`_CRS`, `_DEP`, `_STR`), variable-length package null stripping, reference-count handling after replacement, and refusal paths where repair must fail with operand-type errors.

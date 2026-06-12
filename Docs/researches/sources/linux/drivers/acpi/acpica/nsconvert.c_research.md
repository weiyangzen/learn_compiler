# Research: sources/linux/drivers/acpi/acpica/nsconvert.c

**Purpose**
This file implements object conversions used while repairing return values from predefined ACPI names. The conversions are policy-driven and narrower than generic AML implicit conversions.

**Important APIs/Data Structures**
- `acpi_ns_convert_to_integer`, `acpi_ns_convert_to_string`, `acpi_ns_convert_to_buffer`.
- `acpi_ns_convert_to_unicode`: ASCII string to UTF-16 buffer.
- `acpi_ns_convert_to_resource`: synthesizes an end-tag resource buffer.
- `acpi_ns_convert_to_reference`: resolves a string pathname to a named reference object.
- Uses `union acpi_operand_object`, namespace lookup state, and resource descriptor constants.

**Control Flow**
Each conversion switches on the source object type and either creates a new operand object or rejects the conversion. Integer conversion accepts strings and small buffers. String conversion handles integer zero specially as an empty string and copies raw buffer bytes until NUL. Buffer conversion accepts integers, strings, and integer-only packages. Unicode conversion passes through valid buffers but converts strings into 16-bit character buffers. Resource conversion repairs missing/zero/empty returns into a minimal end-tag descriptor. Reference conversion internalizes a string pathname, resolves it with `acpi_ns_lookup`, then creates an `ACPI_REFCLASS_NAME` object and references the target node/object.

**Dependencies**
Depends on operand-object constructors, generic execution-layer converters, namespace name internalization/lookup, and resource macros from `amlresrc.h`.

**Integration Points**
`nsrepair.c` uses these functions during predefined return-value repair. `acpi_ns_convert_to_reference` also ties return repair back into namespace resolution rules from `nsaccess.c`.

**Risks**
These repairs can normalize broken firmware behavior, which is useful but may hide upstream AML defects. Reference conversion is especially sensitive because it manufactures live namespace references from returned strings.

**Test/Build Signals**
Important cases include integer-zero to empty string, package-to-buffer with non-integer elements, short buffers rejected as Unicode, zero/empty resource-template repairs, and string references that fail namespace lookup.

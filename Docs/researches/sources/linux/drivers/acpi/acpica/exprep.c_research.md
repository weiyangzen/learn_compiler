# Research: sources/linux/drivers/acpi/acpica/exprep.c

## Purpose
Builds and initializes ACPICA field objects before they are attached to namespace nodes. This is the setup layer for region fields, bank fields, index fields, and buffer fields, with most of the complexity concentrated in computing access width, byte alignment, and bit offsets.

## Important APIs/Data Structures
- `acpi_ex_decode_field_access` derives access bit width and byte alignment from AML field flags.
- `acpi_ex_prep_common_field_object` initializes the shared `common_field` portion of a field operand object.
- `acpi_ex_prep_field_value` allocates the final field object from `struct acpi_create_field_info` and attaches it to `info->field_node`.
- Important fields include `common_field.access_byte_width`, `base_byte_offset`, `start_field_bit_offset`, `field.resource_buffer`, `bank_field.region_obj`, `bank_field.bank_obj`, `index_field.index_obj`, and `index_field.data_obj`.

## Control Flow
The file first decodes the access model from AML flags. `AnyAcc` currently degrades to byte access unless `ACPI_UNDER_DEVELOPMENT` is enabled, where a dormant access-width generator exists. `acpi_ex_prep_common_field_object` stores flags/attributes/length, derives access width, rounds the field position down to the nearest aligned parent address, and computes the bit offset within the first access unit. `acpi_ex_prep_field_value` validates the backing region for non-index fields, allocates the operand object, fills the common state, and then branches by field subtype: region fields bind the region object and optional connection/resource data; bank fields capture bank register/value metadata and AML pointers for deferred evaluation; index fields capture index/data register objects and compute the byte-oriented index register value. The completed object is finally attached to the namespace node and the local reference is dropped.

## Dependencies
Includes `accommon.h`, `acinterp.h`, `amlcode.h`, `acnamesp.h`, and `acdispat.h`. It relies on namespace attachment helpers, buffer/package argument evaluation, and parse-object metadata for deferred field initialization.

## Integration Points
This file sits between namespace creation/disassembly and actual field IO. Later read/write paths in the executor assume these precomputed offsets and widths are correct. Generic serial bus and GPIO support also depend on the connection/resource metadata stored here.

## Risks
Field alignment logic is sensitive because later region accesses trust these cached offsets exactly. The dormant `ACPI_UNDER_DEVELOPMENT` path shows that `AnyAcc` optimization is intentionally unfinished. Bank and index fields retain extra references to attached objects and cache AML positions for deferred evaluation, so leaks or stale AML pointers would have broad downstream effects.

## Test/Build Signals
There are strong `ACPI_DB_BFIELD` debug prints for offset/granularity calculations and explicit status returns for bad region types, invalid field access types, and missing index objects. Relevant coverage comes from AML declaring each field subtype, EC fields wider than 8 bits, connection-based serial fields, and alignment edge cases around non-byte-starting bit positions.

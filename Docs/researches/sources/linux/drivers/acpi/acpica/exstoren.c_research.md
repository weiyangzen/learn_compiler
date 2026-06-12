# Research: sources/linux/drivers/acpi/acpica/exstoren.c

## Purpose
Supplies lower-level store helpers for namespace/object destinations. It resolves source references relative to a target type and performs type-preserving or implicitly converting value copies into destination operand objects.

## Important APIs/Data Structures
- `acpi_ex_resolve_object` prepares a source for storage based on the destination type.
- `acpi_ex_store_object_to_object` copies the source value into a destination operand object, optionally replacing the destination object pointer.
- Type conversion is delegated to `acpi_ex_convert_to_target_type`; scalar truncation uses `acpi_ex_truncate_for32bit_table`.

## Control Flow
`acpi_ex_resolve_object` first categorizes the target type. Integer/string/buffer destinations and all field-like targets allow reference resolution and then require the source to be integer, string, buffer, or a table reference unless the active opcode is `CopyObject`. Alias targets are treated as internal errors because alias resolution should have happened earlier. `acpi_ex_store_object_to_object` handles the actual value-level copy: if there is no destination object it simply clones the source; if source and destination types differ it asks the conversion layer for a temporary object of the destination type; once types match it copies by destination type, with direct value assignment for integers, helper-based storage for strings and buffers, and full object cloning for packages. Temporary converted objects are dereferenced before returning.

## Dependencies
Includes `accommon.h`, `acinterp.h`, and `amlcode.h`. It depends on generic value resolution, conversion helpers, object-copy helpers, and the buffer/string store helpers from `exstorob.c`.

## Integration Points
`exstore.c` calls into this file whenever a namespace node with an existing scalar/string/buffer object should retain its type across a store. It is therefore one of the mechanisms that enforce ACPI’s implicit conversion rules for named objects.

## Risks
The distinction between “copy object pointer directly” and “copy the value into an existing typed object” is subtle but important for AML compatibility. Packages are handled by cloning rather than in-place element mutation here, unlike package-index stores in `exstore.c`. Alias targets are assumed impossible, so earlier resolver bugs would surface here as internal errors.

## Test/Build Signals
Status returns clearly distinguish bad operand types, alias misuse, not-implemented destination types, and conversion failures. Good coverage includes integer/string/buffer cross-type stores, copy-object bypass of conversion, package cloning, and 32-bit table truncation of stored integers.

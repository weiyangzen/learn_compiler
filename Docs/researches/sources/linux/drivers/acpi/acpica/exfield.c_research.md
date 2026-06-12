# Research: sources/linux/drivers/acpi/acpica/exfield.c

## Purpose
`exfield.c` is the high-level field read/write layer for AML execution. It decides how field data should be represented to the interpreter, routes special address spaces to custom helpers, and wraps lower-level field extraction/insertion with global-lock handling and operand-shape checks.

## Important APIs and data structures
- `acpi_ex_get_protocol_buffer_length()`
- `acpi_ex_read_data_from_field()`
- `acpi_ex_write_data_to_field()`
- Static protocol table `acpi_protocol_lengths[]` for generic serial bus transfer sizes.
- Relevant field kinds: `ACPI_TYPE_BUFFER_FIELD`, `ACPI_TYPE_LOCAL_REGION_FIELD`, GPIO/SMBus/GSBus/IPMI/PCC special region spaces.

## Control flow
`acpi_ex_get_protocol_buffer_length()` validates a protocol ID against `acpi_protocol_lengths[]` and returns the expected transfer size or `AE_AML_PROTOCOL`.

`acpi_ex_read_data_from_field()` first validates the field object and output slot. Buffer fields lazily resolve arguments through `acpi_ds_get_buffer_field_arguments()` if needed. Region fields in SMBus/GSBus/IPMI/platform-runtime/fixed-hardware spaces bypass normal bitfield extraction and use `acpi_ex_read_serial_bus()`. GPIO fields use `acpi_ex_read_gpio()`. Platform communications channel (PCC) fields are special again: reads are satisfied directly from `internal_pcc_buffer` without invoking a region handler.

For normal fields, the function decides whether the caller should receive an integer or a buffer. Large fields, or `CreateField`-style buffer fields, always return buffers; otherwise they return an integer object backed by `integer.value`. It then optionally takes the global lock via `acpi_ex_acquire_global_lock(field_flags)`, calls `acpi_ex_extract_from_field()`, releases the lock, and either returns the created object or dereferences it on failure.

`acpi_ex_write_data_to_field()` mirrors the shape checks and special-space routing:
- GPIO uses `acpi_ex_write_gpio()`,
- SMBus/GSBus/IPMI/platform-runtime/fixed-hardware use `acpi_ex_write_serial_bus()`,
- PCC writes update `internal_pcc_buffer` directly and only invoke the region handler when writing the COMD field offsets for master subspaces.
For ordinary writes it normalizes the source operand into a raw pointer/length pair from integer, buffer, or string storage, takes the global lock if required, and calls `acpi_ex_insert_into_field()`.

## Dependencies
- Buffer-field and region-argument evaluators from the dispatcher layer.
- Low-level field bit packing in `exfldio.c`.
- Special bus helpers such as `acpi_ex_read_serial_bus()`, `acpi_ex_write_serial_bus()`, `acpi_ex_read_gpio()`, `acpi_ex_write_gpio()`.
- Global lock helpers from the executor/mutex path.

## Integration points
- This file is the main typed interface above `exfldio.c`’s raw bitfield algorithms.
- Region objects and handlers from `excreate.c`/`evxfregn.c` ultimately back region-field accesses handled here.
- Protocol length decoding feeds generic serial-bus field behavior elsewhere in ACPICA.

## Risks
- Representation choice is subtle: small fields become integers except for `CreateField` buffer fields, which stay buffers for compatibility.
- PCC access deliberately bypasses handlers except for command fields, so callers must understand that writes may or may not trigger transport work.
- Global-lock use depends on field flags; incorrect flags would make access ordering differ from firmware expectations.

## Test/build signals
- Good signals include correct integer-vs-buffer return shapes, successful special-space routing for GPIO/serial/PCC fields, and correct global-lock bracketing around ordinary field extraction/insertion.

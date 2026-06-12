# Research: sources/linux/drivers/acpi/acpica/exserial.c

## Purpose
Handles executor reads and writes for serial-style address spaces, specifically GPIO fields and generic serial bus style regions such as SMBus, IPMI, GSBus, Platform Runtime Mechanism, and Fixed Hardware fields.

## Important APIs/Data Structures
- Public entry points are `acpi_ex_read_gpio`, `acpi_ex_write_gpio`, `acpi_ex_read_serial_bus`, and `acpi_ex_write_serial_bus`.
- Field metadata comes from `union acpi_operand_object` members like `field.pin_number_index`, `field.bit_length`, `field.attribute`, and `field.region_obj->region.space_id`.
- Shared helpers are `acpi_ex_access_region`, `acpi_ex_acquire_global_lock`, `acpi_ex_release_global_lock`, and `acpi_ex_get_protocol_buffer_length`.
- Buffer objects for serial transfers are created with `acpi_ut_create_buffer_object`.

## Control Flow
GPIO access bypasses the generic bit-field machinery and treats the field bit offset as a pin index plus pin count. Reads pass a caller-owned buffer to `acpi_ex_access_region`; writes require an integer source and pass the integer storage directly. Serial-bus reads choose a transfer-buffer size and function encoding from the region space and accessor attribute, allocate a local buffer, optionally reject unsupported direct-read GSBus protocols, acquire the global lock if requested by field flags, perform the region access, and return the populated buffer object. Writes require a buffer source, select the correct protocol-dependent transfer size, clone or truncate the user buffer into a newly allocated bidirectional transfer buffer, run the region access under the global lock, and return the same buffer because many protocols place status/response data in the outbound frame.

## Dependencies
Includes `accommon.h`, `acdispat.h`, `acinterp.h`, and `amlcode.h`. It depends on region-access infrastructure, global-lock helpers, and address-space protocol constants defined elsewhere in ACPICA.

## Integration Points
This file is reached from field read/write paths once field preparation has tagged a field as generic serial bus or GPIO backed. It is therefore tightly coupled to `exprep.c` field metadata and to installed operation-region handlers for the relevant address spaces.

## Risks
Protocol framing is subtle: SMBus and GSBus encode protocol IDs in the upper 16 bits of the function argument, and some GSBus attributes are illegal for direct reads. The code also returns dynamically allocated buffers even for writes, so callers must honor ownership. Any mismatch between field metadata and region space ID will lead to invalid-space or protocol errors.

## Test/Build Signals
The file emits explicit AML protocol/operand/space diagnostics and uses `ACPI_DB_BFIELD` logging around GPIO operations. Good coverage would include GPIO integer writes, serial-bus reads and writes for each supported space ID, GSBus protocol-length derivation, and source buffer truncation to fixed protocol sizes.

# Research: sources/linux/drivers/acpi/acpica/hwxface.c

**Purpose**
This file provides exported, public-facing ACPICA hardware interfaces: system reset, generic-address reads/writes, ACPI bit-register access, and extraction of firmware sleep type data from `\_Sx` objects.

**Important APIs/Data Structures**
- `acpi_reset()`: writes the FADT reset register, bypassing port validation for system I/O resets.
- `acpi_read()` / `acpi_write()`: thin wrappers over GAS hardware access helpers.
- `acpi_read_bit_register()` / `acpi_write_bit_register()`: normalized bitfield access for PM1/PM2 registers.
- `acpi_get_sleep_type_data()`: evaluates a sleep-state namespace object and decodes one- or two-integer packages.
- Uses `struct acpi_generic_address`, `struct acpi_bit_register_info`, and `struct acpi_evaluate_info`.

**Control Flow**
`acpi_reset` validates reset-register presence in `acpi_gbl_FADT` and chooses direct OSL port I/O vs generic hardware write based on address space. Bit-register reads fetch the parent register then mask/shift. Bit-register writes acquire the raw hardware lock, perform read/modify/write for enable/control registers, and special-case PM1 status because status bits clear-on-write-one. `acpi_get_sleep_type_data` allocates evaluation state, calls `acpi_ns_evaluate` on the relevant `\_Sx`, validates that the return object is a package, decodes supported layouts, and frees the return object and info block.

**Dependencies**
Depends on generic hardware access helpers, namespace evaluation, predefined sleep-state names, raw lock services, and FADT globals.

**Integration Points**
This file bridges namespace-side sleep metadata and low-level hardware control. `hwxfsleep.c` consumes `acpi_get_sleep_type_data`, while many external ACPICA consumers use the exported read/write/reset APIs directly.

**Risks**
Incorrect lock handling or PM1 status semantics can corrupt hardware state. `acpi_get_sleep_type_data` trusts predefined-name validation to have already logged package warnings, so malformed firmware objects can still surface as runtime sleep failures.

**Test/Build Signals**
Multiple functions are exported symbols, so they represent stable entry points. Relevant tests include reset-register space handling, PM1 status clear behavior, null parameter rejection, and both legal `_Sx` package encodings.

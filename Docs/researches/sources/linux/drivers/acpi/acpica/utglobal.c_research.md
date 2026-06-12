# Research: sources/linux/drivers/acpi/acpica/utglobal.c

## Purpose
Defines static global tables, name lists, and preinitialized constant metadata used throughout ACPICA for namespace bootstrapping, hardware register decoding, and debug formatting.

## Important APIs/data structures
- Predefined namespace seed list: `acpi_gbl_pre_defined_names[]`.
- Power-state name arrays: `acpi_gbl_sleep_state_names`, `acpi_gbl_lowest_dstate_names`, `acpi_gbl_highest_dstate_names`.
- Hardware metadata: `acpi_gbl_bit_register_info[]`, `acpi_gbl_fixed_event_info[]`.
- Utility text tables: lower/upper hex digits and optional PLD string lists.
- Exported globals: `acpi_gbl_FADT`, `acpi_dbg_level`, `acpi_dbg_layer`, `acpi_gpe_count`, `acpi_current_gpe_count`.

## Control flow
There is no executable control flow in this file; it is a definition unit. The key behavior is in the values themselves: predefined namespace objects seed `_GPE`, `_PR_`, `_SB_`, `_TZ_`, `_REV`, `_OS_`, `_GL_`, and `_OSI`; hardware arrays map bit-register IDs to parent registers, bit positions, and masks; fixed-event descriptors map events to their status/enable bit registers.

## Dependencies
- ACPICA core headers for all struct/enum definitions.
- Build macros such as `ACPI_REDUCED_HARDWARE`, `ACPI_DISASSEMBLER`, and `ACPI_ASL_COMPILER` gate portions of the definitions.

## Integration points
Consumed broadly by initialization, namespace construction, hardware/event management, and debug helpers. `utinit.c` initializes mutable globals, while this file supplies the static defaults and lookup tables those mutable paths rely on.

## Risks
- Table ordering must stay synchronized with enum ordering in headers; drift would cause silent misdecoding.
- Predefined namespace object defaults, especially `_REV` and `_OSI`, influence interpreter-visible firmware behavior.

## Test/build signals
- Build-time consistency is the main signal: mismatched enum sizes or struct layouts tend to fail compilation or misbehave widely.
- Useful checks include validating predefined-name seed behavior and bit-register/fixed-event lookups against expected constants.

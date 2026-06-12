# Research: sources/linux/drivers/acpi/acpica/hwregs.c

## Purpose
Implements generalized read/write access to ACPI fixed hardware registers and generic address structures (GAS), including validation, access-width selection, PM1/PM2/timer/SMI command helpers, and status clearing.

## Important APIs/Data Structures
- GAS primitives: `acpi_hw_validate_register`, `acpi_hw_read`, `acpi_hw_write`.
- Fixed-register helpers: `acpi_hw_clear_acpi_status`, `acpi_hw_get_bit_register_info`, `acpi_hw_write_pm1_control`, `acpi_hw_register_read`, `acpi_hw_register_write`.
- Local helpers: `acpi_hw_get_access_bit_width`, `acpi_hw_read_multiple`, `acpi_hw_write_multiple`.
- Key data sources are `struct acpi_generic_address`, `acpi_gbl_FADT`, `acpi_gbl_xpm1a_status`, `acpi_gbl_xpm1b_status`, and `acpi_gbl_bit_register_info`.

## Control Flow
The file first determines an appropriate access width from GAS metadata, distinguishing FADT “register” style GAS entries from region-style GAS descriptors and constraining IO accesses to 32 bits. Validation then checks for null/zero addresses, supported address spaces, supported access widths, and whether the requested maximum width can represent the register. `acpi_hw_read` and `acpi_hw_write` iterate across the register in chunks of the chosen access width, reading or writing each slice from memory or IO space and assembling/disassembling the final value with bit helpers. Reduced-hardware-disabled sections layer fixed-register semantics on top: clearing ACPI status acquires the hardware lock, writes PM1 status clear bits, then clears every GPE block; PM1 control writes preserve ignored/spec-reserved bits via read-modify-write; PM1 status writes clear preserved bits by forcing zero; PM1 A/B dual registers are handled through OR-on-read and duplicate-write semantics in the `*_multiple` helpers.

## Dependencies
Includes `accommon.h` and `acevents.h`. It relies on OS memory/IO accessors, low-level port helpers, FADT globals, the hardware raw lock, and GPE list walkers. Large sections are compiled only for non-reduced-hardware configurations.

## Integration Points
This is a foundational hardware utility used by sleep/mode code, region handlers, and event/status management. Anything in ACPICA that needs direct PM register access eventually funnels through this module.

## Risks
Bit-preservation semantics for PM1/PM2 control and status registers are specification-sensitive and easy to get subtly wrong. GAS region versus register interpretation is also nontrivial; access-width selection changes how multi-part reads and writes are chunked. Since invalid or optional addresses return distinct statuses, callers must correctly distinguish unsupported hardware from real failures.

## Test/Build Signals
Build signals include the `!ACPI_REDUCED_HARDWARE` conditional sections. Runtime diagnostics cover unsupported spaces/access widths, too-small caller widths, and unknown register IDs. Useful coverage includes unaligned/region-style GAS entries, PM1 dual-register reads/writes, PM2 control preservation, timer access, SMI command reads/writes, and full status clearing across fixed events plus GPE blocks.

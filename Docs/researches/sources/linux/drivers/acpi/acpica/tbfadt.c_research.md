# Research: sources/linux/drivers/acpi/acpica/tbfadt.c

## Purpose
`tbfadt.c` normalizes the firmware-provided FADT into ACPICA's internal form and uses it to discover the DSDT and FACS. The file exists to hide ACPI revision differences, 32-bit versus 64-bit address mismatches, and FADT register layout quirks behind one canonical `acpi_gbl_FADT`.

## Important APIs/data structures
- `acpi_tb_parse_fadt()` maps the installed FADT, verifies its checksum, creates the local canonical copy, and installs the dependent DSDT/FACS tables.
- `acpi_tb_create_local_fadt()` clears and repopulates `acpi_gbl_FADT`, derives `acpi_gbl_reduced_hardware`, then runs conversion/setup helpers.
- `acpi_tb_convert_fadt()` is the core normalizer. It iterates `fadt_info_table[]`, expands legacy 32-bit register addresses into `struct acpi_generic_address`, validates required/optional fields, and warns on length/address mismatches.
- `acpi_tb_setup_fadt_registers()` computes the split PM1 status/enable GAS objects from event-block definitions using `fadt_pm_info_table[]`.
- Local helpers `acpi_tb_init_generic_address()` and `acpi_tb_select_address()` encapsulate GAS initialization and 32/64-bit address selection policy.
- Key globals are `acpi_gbl_FADT`, `acpi_gbl_xpm1a_status`, `acpi_gbl_xpm1a_enable`, `acpi_gbl_dsdt_index`, `acpi_gbl_facs_index`, and `acpi_gbl_xfacs_index`.

## Control flow
The file's main path is `acpi_tb_parse_fadt()`: obtain the installed FADT descriptor from `acpi_gbl_root_table_list`, call `acpi_tb_get_table()`, ignore checksum failure for continuation purposes, build the local canonical FADT, release the mapped firmware table with `acpi_tb_put_table()`, and finally install the DSDT/FACS/XFACS pointed to by the normalized addresses.

Normalization is two-stage. `acpi_tb_create_local_fadt()` copies as much of the firmware table as ACPICA understands, then `acpi_tb_convert_fadt()` patches reserved fields for short legacy FADTs, forces the internal header length to `sizeof(struct acpi_table_fadt)`, resolves DSDT/FACS/register addresses, and validates required blocks. `acpi_tb_setup_fadt_registers()` then derives the PM1 status/enable GAS entries used by later hardware code.

## Dependencies
- Includes `accommon.h` and `actables.h`.
- Calls table-manager services such as `acpi_tb_get_table()`, `acpi_tb_put_table()`, and `acpi_tb_install_standard_table()`.
- Uses checksum support via `acpi_ut_verify_checksum()`.
- Relies on many global policy flags: `acpi_gbl_use32_bit_fadt_addresses`, `acpi_gbl_use_default_register_widths`, and reduced-hardware state.

## Integration points
This file is the bridge between root-table discovery and later namespace/hardware initialization. Its output feeds:
- table loading, by populating `acpi_gbl_dsdt_index` and FACS indexes;
- fixed-event and register access code, by filling `acpi_gbl_FADT` GAS fields and PM1 split-register globals;
- platform policy, through warnings about malformed firmware and optional 32-bit-address override behavior.

## Risks
- The code intentionally continues after checksum problems to salvage DSDT/FACS addresses, so later subsystems may operate on firmware that was already diagnosed as suspect.
- Register width truncation in `acpi_tb_init_generic_address()` caps GAS `bit_width` at 255 bits, with a special case for GPE blocks; this is pragmatic but means the GAS itself cannot fully encode oversized legacy blocks.
- Address mismatch handling depends on global policy flags, so behavior can differ across boot configurations.
- Required-field validation is warning/error oriented rather than hard-fail, which preserves bootability but can defer faults into later hardware access paths.

## Test/build signals
The source contains no unit tests. The main built-in signals are compile-time constants/macros (`ACPI_FADT_OFFSET`, `ACPI_PM1_REGISTER_WIDTH`, `ACPI_FADT_HW_REDUCED`) and runtime diagnostics (`ACPI_BIOS_WARNING`, `ACPI_BIOS_ERROR`, `ACPI_INFO`). A useful validation target is firmware with mismatched 32/64-bit FADT addresses or bad register lengths, because this file explicitly logs and repairs those cases.

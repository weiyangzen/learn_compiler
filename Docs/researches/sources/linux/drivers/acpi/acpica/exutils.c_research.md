# Research: sources/linux/drivers/acpi/acpica/exutils.c

## Purpose
Provides common interpreter utilities: lock entry/exit, global-lock mediation for field accesses, integer truncation for 32-bit tables, and a few ACPI-specific formatting and validation helpers.

## Important APIs/Data Structures
- `acpi_ex_enter_interpreter` and `acpi_ex_exit_interpreter` acquire and release the interpreter and namespace mutexes.
- `acpi_ex_truncate_for32bit_table` enforces 32-bit integer semantics when `acpi_gbl_integer_byte_width == 4`.
- `acpi_ex_acquire_global_lock` and `acpi_ex_release_global_lock` honor field lock rules via `acpi_gbl_global_lock_mutex`.
- Formatting helpers are `acpi_ex_eisa_id_to_string`, `acpi_ex_integer_to_string`, and `acpi_ex_pci_cls_to_string`.
- `acpi_is_valid_space_id` validates operation-region IDs against predefined and user ranges.

## Control Flow
Interpreter entry acquires the interpreter mutex first and then the namespace mutex; exit releases them in the reverse semantic order. Global-lock helpers check the AML field lock-rule bit and only take or release the global lock when required. Integer truncation validates descriptor type and object type before masking high bits for 32-bit tables. Decimal formatting counts digits with the local `acpi_ex_digits_needed` helper and then builds the string right-to-left using repeated division. Space-ID validation simply rejects IDs in the reserved gap between predefined regions and user-defined ranges, except for the explicitly allowed Data Table and Fixed Hardware IDs.

## Dependencies
Defines `DEFINE_AML_GLOBALS` before including `amlcode.h`, making this the translation unit that owns certain AML global definitions. Otherwise it depends on `accommon.h`, `acinterp.h`, OS thread-ID access, mutex helpers, and numeric utility helpers.

## Integration Points
These helpers are used broadly throughout the executor and hardware layers. Blocking paths in `exsystem.c` rely on the interpreter entry/exit helpers, field IO paths rely on the global-lock helpers, and store logic uses 32-bit truncation when writing integers into named objects.

## Risks
This file owns lock ordering for the interpreter, so any change can cause global deadlocks. The `DEFINE_AML_GLOBALS` role also means moving or duplicating definitions would create linkage issues. The space-ID validator encodes policy rather than capability probing, so new address-space constants would require updates here.

## Test/Build Signals
Lock-acquire/release failures are logged as hard errors, and oversized EISA IDs are warned about before truncation. Useful coverage includes interpreter blocking paths, field accesses with and without lock rules, 32-bit integer truncation, and string formatting for boundary numeric values and region IDs.

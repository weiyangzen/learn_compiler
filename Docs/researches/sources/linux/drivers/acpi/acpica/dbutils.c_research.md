# Research: sources/linux/drivers/acpi/acpica/dbutils.c

## Purpose

`dbutils.c` provides small shared AML debugger utilities: command-argument matching, output routing, namestring normalization, namespace lookup from debugger input, external-object dumping, and a few obsolete parse/buffer helpers retained behind feature guards.

## Important APIs and Data Structures

- `acpi_db_match_argument`: prefix-style command matcher over `struct acpi_db_argument_info` arrays.
- `acpi_db_set_output_destination`: updates debugger output flags and corresponding debug levels.
- `acpi_db_dump_external_object`: recursively prints `union acpi_object` values returned from `acpi_evaluate_object`.
- `acpi_db_prep_namestring`, `acpi_db_local_ns_lookup`: convert user path syntax into ACPICA namespace lookups.
- `acpi_db_uint32_to_hex_string`: fixed-width hexadecimal formatting helper.
- Obsolete helpers under `ACPI_OBSOLETE_FUNCTIONS`: `acpi_db_second_pass_parse` and `acpi_db_dump_buffer`.

## Control Flow

- Argument matching rejects empty input, then scans the candidate table until the user string is found as a prefix of an argument entry.
- Output destination updates the global debugger routing flags and selects either file-oriented or console-oriented debug levels.
- External-object dumping indents by recursion level and formats each ACPI external type, recursively descending into packages and bridging local references back into the internal-object display path.
- Namestring preparation uppercases input, rewrites a leading `/` into `\\`, skips a root prefix, and converts separators to `.` for ACPICA internalization.
- Local namespace lookup normalizes the user string, internalizes it with `acpi_ns_internalize_name`, and performs a root-based `acpi_ns_lookup`.
- The obsolete second-pass parser walks a parse tree, reparses method bodies using load-pass callbacks, and adjusts AML offsets for nested parse ops.

## Dependencies

- Shared debugger globals: `acpi_gbl_db_output_flags`, `acpi_gbl_db_output_to_file`, `acpi_gbl_db_debug_level`, `acpi_gbl_db_console_debug_level`.
- Namespace services: `acpi_ns_internalize_name`, `acpi_ns_lookup`.
- Debug/output helpers: `acpi_ut_print_string`, `acpi_ut_debug_dump_buffer`, `acpi_db_display_internal_object`.
- Parser/dispatcher helpers for obsolete support: `acpi_ds_create_walk_state`, `acpi_ps_parse_aml`, `acpi_ds_load1_begin_op`, `acpi_ds_load1_end_op`.

## Integration Points

- Almost every debugger command file depends on `acpi_db_match_argument`, `acpi_db_set_output_destination`, or namestring preparation.
- `dbmethod.c` and `dbtest.c` use the external-object dumper to show returned values after evaluation.
- Namespace-oriented commands in `dbnames.c` use namestring normalization and local lookup to resolve user-supplied paths.

## Risks

- `acpi_db_match_argument` intentionally accepts prefixes, which is convenient but can become ambiguous if argument tables gain conflicting entries.
- Namestring normalization is debugger-centric and may not preserve every user intent for malformed or mixed-separator inputs.
- The obsolete parser path is unlikely to receive broad runtime coverage and could drift from modern parser assumptions.

## Test and Build Signals

- The obsolete parse and raw buffer-dump helpers only exist when `ACPI_OBSOLETE_FUNCTIONS` is enabled.
- Most runtime validation is visible through debugger behavior: command parsing, output redirection, namespace lookup success, and returned-object printing.
- The file is a utility layer with no self-tests; its correctness is usually inferred from the higher-level debugger commands that call it.

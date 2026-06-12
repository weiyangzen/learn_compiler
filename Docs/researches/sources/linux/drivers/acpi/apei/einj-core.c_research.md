# Research: sources/linux/drivers/acpi/apei/einj-core.c

## Purpose
This file is the core ACPI EINJ implementation for firmware-first hardware error injection. It discovers the EINJ table, validates supported error types, exposes a debugfs control surface, and executes the ACPI instruction sequences needed to stage and trigger injections.

## Important APIs/data structures
- `struct set_error_type_with_address` and `struct einjv2_extension_struct` model ACPI 5+/6.5 parameter blocks, including EINJv2 component syndrome data.
- `einj_get_available_error_type()`, `einj_error_inject()`, and `einj_cxl_rch_error_inject()` are the exported operational entry points.
- `struct apei_exec_context`, `einj_ins_type[]`, and `apei_resources` are the execution/interpreter layer used to run ACPI WHEA action entries safely.
- Debugfs state is carried in `error_type`, `error_flags`, `error_param1..4`, `vendor_flags`, `syndrome_data`, and `einj_debug_dir`.

## Control flow
- `einj_init()` creates a faux device; successful creation marks `einj_initialized` true.
- `einj_probe()` fetches `ACPI_SIG_EINJ`, validates table shape, queries supported error types, collects/resources/maps GARs, locates the parameter block, and creates debugfs files.
- Injection paths validate requested types and address ranges in `einj_error_inject()`, then serialize execution with `einj_mutex` and call `__einj_error_inject()`.
- `__einj_error_inject()` runs BEGIN/SET/EXECUTE/CHECK/STATUS/GET_TRIGGER/END actions, writes ACPI v4/v5/v6.5 parameter structures into mapped firmware memory, and optionally triggers the injected fault via `__einj_error_trigger()`.
- `einj_remove()` unmaps parameter memory, releases APEI resources, removes debugfs, and drops the ACPI table reference.

## Dependencies
- Relies on ACPI table access, APEI execution helpers, GAR mapping helpers, resource conflict tracking, debugfs, faux devices, and generic kernel memory/IO APIs.
- CXL-specific type handling is shared with `einj-cxl.c` through exported helpers and `einj_initialized`.

## Integration points
- Exposes debugfs under the APEI debugfs root for manual testing.
- Exports injection helpers consumed by CXL code and potentially other RAS test paths.
- Uses firmware-owned memory/register regions described by EINJ, so behavior is tightly coupled to platform ACPI correctness.

## Risks
- Firmware bugs are the dominant failure mode: malformed parameter blocks, bogus trigger tables, unsupported busy/status behavior, or unsafe target addresses.
- Injection into memory-like ranges is guarded, but the code still trusts firmware semantics after validation.
- Vendor-defined and EINJv2 paths add complexity around variable-length parameter blocks and component arrays.

## Test/build signals
- Built as a module via `module_init()`/`module_exit()`, with runtime success signaled by `Error INJection is initialized.` logs and debugfs creation.
- Error handling explicitly reports malformed tables, resource conflicts, trigger-table issues, and timeout conditions, which are useful bring-up signals.

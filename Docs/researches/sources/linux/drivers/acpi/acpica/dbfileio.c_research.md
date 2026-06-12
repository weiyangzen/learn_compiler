# Research: sources/linux/drivers/acpi/acpica/dbfileio.c

## Purpose
`dbfileio.c` provides AML debugger file-oriented commands that are meaningful primarily in application/user-space builds: opening and closing a redirected debug-output file and loading ACPI tables from a previously prepared list.

## Important APIs/Data Structures
- `acpi_db_close_debug_file` closes `acpi_gbl_debug_file`, clears `acpi_gbl_db_output_to_file`, and reports the closed filename.
- `acpi_db_open_debug_file` replaces any existing debug file, opens a new file with `fopen(name, "w+")`, records the filename, and enables file output.
- `acpi_db_load_tables` iterates a linked list of `struct acpi_new_table_desc`, calls `acpi_load_table` for each table, and reports per-table success or errors.

## Control Flow
- All logic is wrapped in `#ifdef ACPI_APPLICATION`; file operations are not intended for kernel-mode debugger use.
- Debug-file open flow is simple: close current file if needed, open new file, update globals, and enable file redirection.
- Table-load flow walks the linked list sequentially, installing one table at a time and exiting on the first failure.
- Duplicate-table detection is handled explicitly by special-casing `AE_ALREADY_EXISTS`.

## Dependencies
- Includes `accommon.h`, `acdebug.h`, and `actables.h`.
- Under `ACPI_APPLICATION`, also includes `acapps.h` for table-list/file helpers.
- Uses global debugger file-output state plus `acpi_load_table` from the core table-management path.

## Integration Points
- `dbinput.c` dispatches `OPEN`, `CLOSE`, and `LOAD` commands into this module.
- Successful `LOAD` operations feed tables into the same ACPICA table-install/load machinery described by `actables.h`.
- Redirected output affects execution and display modules indirectly because they consult debugger output-destination globals.

## Risks
- File I/O errors are handled minimally; open failure reports but does not preserve an alternate output sink beyond the existing console behavior.
- `acpi_db_load_tables` stops at first install failure, so partial table-list loads are possible.
- Because file commands are application-only, behavior can diverge noticeably from kernel debugger builds.

## Test/Build Signals
- `#ifdef ACPI_APPLICATION` and nested `#ifdef ACPI_DEBUGGER` are the main build signals.
- Runtime validation is straightforward: open/close should toggle file-output state, and table loads should report either successful install/load or a concrete ACPICA status like `AE_ALREADY_EXISTS`.
- The file contains no self-tests; correctness is exercised through debugger commands that drive these entry points.

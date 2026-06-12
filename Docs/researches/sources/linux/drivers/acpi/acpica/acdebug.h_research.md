# Research: sources/linux/drivers/acpi/acpica/acdebug.h

## Purpose
`acdebug.h` is the interface definition for the ACPICA AML debugger. It exposes command metadata structures and the debugger entry points used for command dispatch, object display, namespace inspection, method execution, history, and optional file-based table loading.

## Important APIs/Data Structures
- Metadata structures: `struct acpi_db_command_info`, `struct acpi_db_command_help`, `struct acpi_db_argument_info`, `struct acpi_db_execute_walk`.
- Debugger execution hooks: `acpi_db_single_step()`, `acpi_db_signal_break_point()`, `acpi_db_execute()`, `acpi_db_create_execution_thread()`.
- Namespace/object inspection: `acpi_db_dump_namespace()`, `acpi_db_display_objects()`, `acpi_db_find_name_in_namespace()`, `acpi_db_display_fields()`.
- Conversion helpers: `acpi_db_convert_to_object()`, `acpi_db_convert_to_package()`, `acpi_db_encode_pld_buffer()`.
- Front-end controls: `acpi_db_command_dispatch()`, `acpi_db_user_commands()`, history helpers, and debug-file helpers.

## Control Flow
Typical debugger flow is user input to tokenization and command dispatch, then into either display routines, namespace walks, method execution, or table-management helpers. The header also exposes single-step and breakpoint-oriented hooks that integrate directly with AML walk-state execution.

## Dependencies
It depends on ACPICA walk-state, parse-object, operand-object, namespace-node, PLD, and table-descriptor types. When `ACPI_DISASSEMBLER` is enabled it also includes `acdisasm.h`, so debugger and disassembler features can share decode/display support.

## Integration Points
This header integrates with the optional ACPICA debugger objects listed in the Makefile (`dbcmds.o`, `dbexec.o`, `dbinput.o`, and related files). It also touches the parser, namespace, object model, and table-loading paths.

## Risks
Because the debugger can execute methods, inspect mutable runtime state, and spawn execution threads, it sits on sensitive interpreter paths. Mis-synchronization, unsafe conversions from user text to runtime objects, or stale namespace assumptions can produce hard-to-reason-about failures.

## Test/Build Signals
Build gating is explicit through `CONFIG_ACPI_DEBUGGER` and related ACPICA debug options. Runtime signals are interactive debugger correctness, accurate object displays, and successful method stepping or table loading in debug builds.

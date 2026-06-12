# Research: sources/linux/drivers/acpi/acpica/dbinput.c

## Purpose
`dbinput.c` is the AML debugger's user-facing command front end. It defines the command vocabulary and help text, tokenizes input lines, classifies argument literals, matches commands by prefix, dispatches to debugger back-end modules, and runs the interactive command loop.

## Important APIs/Data Structures
- `enum acpi_ex_debugger_commands` assigns stable command IDs used by the dispatcher switch.
- `acpi_gbl_db_commands[]` maps command names to minimum argument counts.
- `acpi_gbl_db_command_help[]` stores multi-line help text, grouped by topic.
- `acpi_db_get_next_token` tokenizes debugger input and classifies each token as integer, string, buffer, field unit, or package.
- `acpi_db_get_line` copies the raw input into a parse buffer, tokenizes it into global argument arrays, and uppercases the command token.
- `acpi_db_match_command` performs prefix matching against `acpi_gbl_db_commands[]`.
- `acpi_db_command_dispatch` is the central switchboard that calls execution, display, namespace, resource, table, file, and hardware-simulation helpers.
- `acpi_db_user_commands` and `acpi_db_execute_thread` run the outer command loop and background debugger thread.

## Control Flow
- Input processing starts with `acpi_db_get_line`, which tokenizes into `acpi_gbl_db_args[]` and `acpi_gbl_db_arg_types[]`.
- `acpi_db_match_command` then identifies the command ID, using command-prefix matching rather than exact string equality.
- `acpi_db_command_dispatch` optionally records the command in history, validates minimum argument count, and executes a large switch over the command ID.
- History replay commands recurse back into `acpi_db_command_dispatch` with the recovered command line.
- In interactive mode, `acpi_db_user_commands` repeatedly waits for OS command readiness, clears execution-step state, dispatches the current command buffer, then notifies command completion.
- During method single-step execution, `CMD_NULL`, `GO`, `INTO`, `CALL`, and termination-related return codes coordinate with the interpreter/debugger interface instead of behaving like ordinary top-level shell commands.

## Dependencies
- Includes `accommon.h` and `acdebug.h`, plus `acapps.h` in application builds.
- Calls into almost every debugger back-end module: execution, display, namespace, method stepping, resource display, table I/O, file I/O, history, and hardware simulation.
- Relies on global debugger buffers and flags such as `acpi_gbl_db_line_buf`, `acpi_gbl_db_parsed_buf`, `acpi_gbl_db_args[]`, and `acpi_gbl_db_terminate_loop`.

## Integration Points
- This file is the integration hub for `dbcmds.c`, `dbconvert.c`, `dbdisply.c`, `dbexec.c`, `dbfileio.c`, and `dbhistry.c`.
- Token typing here directly controls how `dbconvert.c` will build ACPI objects for method arguments.
- Interactive command-loop integration depends on OS services `acpi_os_wait_command_ready` and `acpi_os_notify_command_complete`.

## Risks
- Prefix matching allows abbreviated commands but can become ambiguous if new commands share prefixes carelessly.
- The tokenizer modifies the parsed input buffer in place and must handle nested packages, quoted strings, and buffer literals correctly; parser edge cases propagate into every execution path.
- Command dispatch mixes top-level shell behavior with step-mode/interpreter control behavior, so return-code semantics must remain precise.
- Many commands are conditionally compiled only in application builds, increasing divergence between build targets.

## Test/Build Signals
- `#ifdef ACPI_APPLICATION` cleanly marks commands unavailable in kernel-only builds, including file operations, background threads, and hardware simulation commands.
- Help-table coverage is a useful sanity signal because each command definition should stay synchronized with dispatcher behavior and minimum-argument rules.
- History replay, nested package parsing, single-step commands, and command-prefix matching are the highest-value runtime checks because they stress the parser and dispatcher rather than only individual back-end functions.

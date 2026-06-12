# Research: sources/linux/drivers/acpi/acpica/dbhistry.c

## Purpose
`dbhistry.c` implements the AML debugger command-history buffer. It stores recent command lines in a fixed-size circular array, lists them for the `HISTORY` command, and retrieves specific or most-recent commands for `!` and `!!` re-execution.

## Important APIs/Data Structures
- `HISTORY_SIZE` fixes the history ring at 40 entries.
- `HISTORY_INFO` stores one command string plus its monotonically increasing command number.
- Static globals `acpi_gbl_history_buffer[]`, `acpi_gbl_lo_history`, `acpi_gbl_num_history`, and `acpi_gbl_next_history_index` maintain ring-buffer state.
- `acpi_db_add_to_history` adds or replaces the next history entry, reallocating storage if the new command is longer than the existing buffer.
- `acpi_db_display_history` prints all active entries in ring order.
- `acpi_db_get_from_history` resolves either an explicit history number or the last command number.
- `acpi_db_get_history_by_index` searches the ring for a matching command number.

## Control Flow
- Commands are inserted sequentially into the ring. Once full, new entries overwrite the oldest slot and advance `acpi_gbl_lo_history`.
- Storage reuse is opportunistic: existing command buffers are retained unless the new string is longer.
- Lookup is linear over the active ring window because history length is small and bounded.
- Command numbers are independent of ring indexes, which lets the debugger present stable command IDs even as the ring wraps.

## Dependencies
- Includes `accommon.h` and `acdebug.h`.
- Depends on global `acpi_gbl_next_cmd_num`, which is updated outside this file and recorded per history entry.
- Uses ACPICA OS allocation/free/printf wrappers rather than raw C library allocation directly.

## Integration Points
- `dbinput.c` calls `acpi_db_add_to_history` for most commands, `acpi_db_display_history` for the `HISTORY` command, and `acpi_db_get_from_history` when dispatching `!` and `!!`.
- Because re-execution feeds the recovered string back into `acpi_db_command_dispatch`, history is part of the debugger's command loop rather than a passive log.

## Risks
- The ring stores raw command strings, so memory management must remain consistent across overwrite cases.
- `!!` is intentionally excluded from history insertion in `dbinput.c`; if that guard regressed, recursive replay could loop indefinitely.
- Retrieval is by command number, not current ring index. Error reporting currently prints the final search index value rather than the requested command number, which can be slightly misleading diagnostically.

## Test/Build Signals
- The bounded ring design makes wraparound behavior a natural runtime test case.
- Command replay (`!`, `!!`) is the main behavioral validation path because it proves both storage and retrieval.
- The file has no compile-time feature gates, so it should be present in any debugger-enabled build that includes command dispatch.

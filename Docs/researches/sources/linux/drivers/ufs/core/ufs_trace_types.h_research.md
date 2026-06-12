# Research: sources/linux/drivers/ufs/core/ufs_trace_types.h

## Purpose
This small header defines local enum values used by UFS tracepoints to classify command direction/status strings and transaction-specific field formats.

## Important APIs/Data Structures
- `enum ufs_trace_str_t` contains command/query/task-management send, completion, and error categories.
- `enum ufs_trace_tsf_t` classifies traced TSF payloads as CDB, OSF, task-management input, or task-management output.

## Control Flow
There is no runtime control flow. The enums are included by `ufs_trace.h`, exported to trace tooling, and used in tracepoint payloads.

## Dependencies
The header has only include guards and no external includes.

## Integration Points
Used by UFS tracepoints and by source files that pass trace classification values to `trace_ufshcd_*()` calls.

## Risks
Enum ordering and names matter for trace output consistency. Adding values requires corresponding symbolic mappings in `ufs_trace.h`.

## Test/Build Signals
Trace-enabled builds should compile the enum mappings in `ufs_trace.h`. Runtime trace output should print the expected strings for command, query, and task-management events.

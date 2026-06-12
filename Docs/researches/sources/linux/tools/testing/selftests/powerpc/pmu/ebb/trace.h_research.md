# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/trace.h

## Purpose
Declares the EBB trace-buffer data model and logging/printing API shared with trace.c users.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct trace_entry`, `struct trace_buffer`.
- Important macros/constants: `TRACE_TYPE_REG`, `TRACE_TYPE_COUNTER`, `TRACE_TYPE_STRING`, `TRACE_TYPE_INDENT`, `TRACE_TYPE_OUTDENT`.

## Control Flow
The usual EBB path initializes a raw event, applies EBB-specific attributes, opens/enables it, programs PMC sample periods, runs a busy or assembly loop, then disables/freezes counters and validates EBB state.

## Dependencies
- Direct includes: `"utils.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `utils.h`.

## Integration Points
- Integration is by inclusion from companion selftest sources in the listed subset.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.

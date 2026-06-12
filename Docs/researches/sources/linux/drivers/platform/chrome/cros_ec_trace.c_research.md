# Research: sources/linux/drivers/platform/chrome/cros_ec_trace.c

## Purpose

This file instantiates ChromeOS EC protocol tracepoints and supplies symbolic name tables for EC command IDs and EC result codes. It makes command traces readable by mapping numeric command/result values to macro names.

## Important APIs/Data Structures

- `TRACE_SYMBOL(a)` expands constants into trace symbolic table entries.
- `EC_CMDS` is a large symbolic list of `EC_CMD_*` values consumed by `__print_symbolic()` in `cros_ec_trace.h`.
- `EC_RESULT` maps `EC_RES_*` result codes to names for trace output.
- `CREATE_TRACE_POINTS` followed by `#include "cros_ec_trace.h"` instantiates the trace events.

## Control Flow

- This C file is compiled once into the Chrome EC trace support object.
- The macro lists are visible while including `cros_ec_trace.h`, so the trace event print formats can resolve command and result names.
- Runtime trace emission happens from `cros_ec_proto.c`; this file provides the generated tracepoint definitions and symbol tables.

## Dependencies

- EC command/result constants from Chrome EC platform headers via `cros_ec_trace.h`.
- Linux tracepoint generation infrastructure.
- The local trace header `cros_ec_trace.h`.

## Integration Points

- `cros_ec_proto.c` calls `trace_cros_ec_request_start()` and `trace_cros_ec_request_done()` around transport xfers.
- Kernel tracing tools display the symbolic command/result names defined here.
- The comment documents a sed command for regenerating `EC_CMDS` from the command header, indicating the list must track the EC ABI.

## Risks

- If new `EC_CMD_*` values are added to the ABI but not to `EC_CMDS`, traces remain functional but print numeric unknowns instead of names.
- Symbolic lists must be valid macro expressions because they are included inside trace event definitions.
- Tracepoint definition should occur in only one translation unit; duplicating `CREATE_TRACE_POINTS` for this header would cause build/link issues.

## Test/Build Signals

- Build success verifies that all listed command and result constants exist in the included EC command headers.
- Runtime trace output from `cros_ec_request_start` and `cros_ec_request_done` should show symbolic command and EC result names for listed values.

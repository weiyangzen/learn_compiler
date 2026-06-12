# Research: sources/linux/drivers/scsi/pm8001/pm80xx_tracepoints.h

## Purpose

`pm80xx_tracepoints.h` declares Linux trace events for PM80xx PM8001 driver instrumentation. It defines the trace system name `pm80xx`, declares event payloads for request issue, request completion, and MPI command construction, and sets trace include metadata so `pm80xx_tracepoints.c` can instantiate the events.

## Important APIs and Data Structures

- `TRACE_SYSTEM pm80xx` names the trace subsystem.
- Include guard logic with `TRACE_HEADER_MULTI_READ` follows the kernel trace-event pattern, allowing normal inclusion and later trace-definition inclusion.
- `TRACE_EVENT(pm80xx_request_issue, ...)` records controller id, PHY id, HBA tag, controller opcode, ATA opcode, and current running request count.
- `TRACE_EVENT(pm80xx_request_complete, ...)` declares the same fields for completion-side instrumentation.
- `TRACE_EVENT(pm80xx_mpi_build_cmd, ...)` records controller id, opcode, tag, inbound queue index, producer index, and consumer index.
- Each event uses `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk` to define call signature, stored fields, assignment, and text formatting.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE pm80xx_tracepoints` tell `<trace/define_trace.h>` where to re-include the event declarations for definition generation.

## Control Flow

The header defines trace event schemas rather than normal control flow. At instrumentation sites, generated helpers such as `trace_pm80xx_request_issue()` capture arguments into the event entry fields and expose them to ftrace/perf-style consumers if the tracepoint is enabled. When included from `pm80xx_tracepoints.c` with `CREATE_TRACE_POINTS`, the final `#include <trace/define_trace.h>` causes the tracepoint definitions to be emitted.

## Dependencies

- Includes `<linux/tracepoint.h>` for the tracepoint macros.
- Includes `pm8001_sas.h`, primarily to share driver types/constants needed by PM80xx trace users and to compile in the driver context.
- Depends on `pm80xx_tracepoints.c` as the single definition site.
- Used by `pm80xx_hwi.c`, which includes this header and calls `trace_pm80xx_request_issue()` in the SATA request path.

## Integration Points

- Provides PM80xx-specific tracepoints visible through Linux tracing under the `pm80xx` system.
- Intended call sites are request issue/completion and MPI command build paths, giving developers a low-overhead way to correlate controller opcodes, tags, queue indices, PHYs, ATA commands, and outstanding request counts.
- Complements existing `pm8001_dbg()` logging by providing structured, runtime-toggleable trace data.

## Risks

- Tracepoint prototype changes must be synchronized with all generated-helper call sites; otherwise the driver will fail to compile.
- The header is included from both normal code and the definition translation unit; include guard and `TRACE_HEADER_MULTI_READ` rules must remain compatible with kernel tracepoint conventions.
- `TRACE_INCLUDE_PATH .` assumes the build context can resolve the trace header from the current trace include path; moving the file or changing build layout may require updating this metadata.
- Declared events are only useful when call sites exist. In the inspected set, `pm80xx_request_issue` is called, while `pm80xx_request_complete` and `pm80xx_mpi_build_cmd` may depend on call sites outside this file set or future instrumentation.

## Test/Build Signals

- Build success confirms the trace macro expansion, include guard, and generated helper prototypes match call sites.
- Tracefs visibility of `events/pm80xx/pm80xx_request_issue`, `pm80xx_request_complete`, and `pm80xx_mpi_build_cmd` confirms runtime registration.
- Enabling `pm80xx_request_issue` while issuing SATA I/O should show records with controller id, PHY id, tag, controller opcode, ATA opcode, and running request count.

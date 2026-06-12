# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dm_event_log.h

## Purpose
This header defines Display Core event logging macros for AUX requests, AUX replies, and custom messages. In this source snapshot, all macros expand to nothing.

## Important APIs/data structures
- `EVENT_LOG_AUX_REQ(ddc, type, action, address, len, data)` is the call shape for logging AUX requests.
- `EVENT_LOG_AUX_REP(ddc, type, replyStatus, len, data)` is the call shape for logging AUX replies.
- `EVENT_LOG_CUST_MSG(tag, a, ...)` is the call shape for custom event messages.

## Control flow
No runtime control flow is generated because each macro is empty. Call sites can compile logging calls without producing code.

## Dependencies
The header has no include dependencies beyond the preprocessor. Its macro parameter names document expected logging inputs without requiring their types.

## Integration points
This file is a logging abstraction point for DC code that wants to instrument AUX or custom events while allowing platforms/builds to compile the logging away.

## Risks
Because logging is disabled here, diagnostics depending on these macros will be absent. Macro arguments are not evaluated, so side effects must never be placed in arguments passed to these macros.

## Test/build signals
Build signals include call sites compiling with these macros defined. Runtime signal is intentionally no emitted event log from these macros in this configuration.

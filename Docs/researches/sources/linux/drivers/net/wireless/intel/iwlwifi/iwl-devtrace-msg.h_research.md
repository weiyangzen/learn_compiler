# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-msg.h

## Purpose
This trace header defines message-oriented iwlwifi tracepoints for error, warning, info, critical, and debug log messages.

## Important APIs/Data Structures
It declares event class `iwlwifi_msg_event` and concrete events `iwlwifi_err`, `iwlwifi_warn`, `iwlwifi_info`, and `iwlwifi_crit`. It also defines `iwlwifi_dbg`, which records a debug level, function name, and formatted message. The tracepoints use `struct va_format` and dynamic string storage.

## Control Flow
Backend logging functions in `iwl-debug.c` build `struct va_format` objects and call these tracepoints. The event class assigns formatted varargs strings into trace buffers, while the debug tracepoint stores level and function metadata before assigning the message.

## Dependencies
The file depends on Linux tracepoint vararg string helpers and `DEV_ENTRY` is not used here because message events are not tied to a device field in the trace payload.

## Integration Points
`iwl-debug.c` mirrors all iwlwifi log messages to these tracepoints. This lets tracing capture messages even when normal debug printing is disabled or rate-limited.

## Risks
The tracepoint consumes varargs through `struct va_format`; callers must pass a valid active `va_list`. Very frequent debug messages can produce large trace buffers. `MAX_MSG_LEN` is defined but not directly used by the dynamic vstring events.

## Test/Build Signals
Build with device tracing enabled. Runtime tests should enable each message tracepoint and emit regular, RFKILL, ratelimited, trace-only, and debug-level messages to confirm formatting and metadata.

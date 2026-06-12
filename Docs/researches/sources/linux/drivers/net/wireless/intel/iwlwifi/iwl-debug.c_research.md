# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-debug.c

## Purpose
This file implements iwlwifi logging helpers behind the macros in `iwl-debug.h`. It sends messages to the kernel device log and mirrors them to iwlwifi tracepoints.

## Important APIs/Data Structures
Exported APIs are `__iwl_warn`, `__iwl_info`, `__iwl_crit`, `__iwl_err`, and conditionally `__iwl_dbg`. The implementations use `struct va_format` to forward varargs to `dev_warn`, `dev_info`, `dev_crit`, `dev_err`, `dev_printk`, and tracepoints such as `trace_iwlwifi_warn`, `trace_iwlwifi_err`, and `trace_iwlwifi_dbg`.

## Control Flow
The `__iwl_fn` macro generates warn/info/crit helpers that print and trace the same formatted message. `__iwl_err` switches on `enum iwl_err_mode`: regular and RFKILL modes print, ratelimited mode prints only if `net_ratelimit()` permits, trace-only avoids device logging, and all modes still trace the error. `__iwl_dbg` is built when debug or device tracing is enabled; it prints only when the debug level is active and optional rate limiting allows it, but always emits the debug tracepoint.

## Dependencies
The file depends on Linux device logging, interrupt/net rate limiting, export symbols, `iwl-drv.h`, `iwl-debug.h`, and `iwl-devtrace.h`.

## Integration Points
Every `IWL_ERR`, `IWL_WARN`, `IWL_INFO`, `IWL_CRIT`, and `IWL_DEBUG_*` macro eventually reaches this file unless compiled out. Trace consumers use the emitted message tracepoints independently of kernel log verbosity.

## Risks
Varargs are consumed twice in `__iwl_err`, so `va_copy` and `va_end` ordering must remain correct. Trace-only still emits tracepoints, which is useful but can surprise callers expecting silence. Debug output depends on global module debug levels, while tracing can still capture messages when normal debug printing is disabled.

## Test/Build Signals
Build with `CONFIG_IWLWIFI_DEBUG`, `CONFIG_IWLWIFI_DEVICE_TRACING`, both, and neither. Runtime checks should cover RFKILL prefixing, ratelimit behavior, trace-only mode, debug-level filtering, and tracepoint emission for all severity helpers.

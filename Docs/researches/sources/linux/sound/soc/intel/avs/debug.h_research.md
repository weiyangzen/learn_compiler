# Research: sources/linux/sound/soc/intel/avs/debug.h

## Purpose
Declares AVS debug/logging helpers and provides no-op fallbacks when debugfs is disabled.

## Important APIs/data structures
Defines log-buffer size/address macros, `avs_log_buffer_status_locked()`, APL log-buffer layout helpers, `AVS_SET_ENABLE_LOGS_OP`, and prototypes/fallbacks for probe component registration, firmware log dumping, and debugfs init/exit.

## Control flow
The only inline control flow locks `trace_lock` around the platform `log_buffer_status` DSP operation. Other definitions select real debugfs behavior under `CONFIG_DEBUG_FS` or compile-time stubs otherwise.

## Dependencies
Depends on AVS messages/register definitions and `struct avs_dev` fields such as firmware/hardware config and trace state.

## Integration points
Included by core, IPC, platform ops, and debugfs code. Platform ops tables use `AVS_SET_ENABLE_LOGS_OP()` to expose chip-specific log-enabling implementations.

## Risks
Macros read from firmware-configured sizes and DSP ops, so they are valid only after firmware configuration is populated. Debugfs stubs return `-EOPNOTSUPP` for probe registration when debugfs is off, which board selection intentionally gates.

## Test/build signals
Build signals are conditional compilation under `CONFIG_DEBUG_FS`. Runtime validation is firmware log capture through debugfs and safe no-op behavior when disabled.

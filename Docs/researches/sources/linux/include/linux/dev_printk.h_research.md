# Research: sources/linux/include/linux/dev_printk.h

## Purpose
`dev_printk.h` declares device-scoped printk helpers, format macros, debug variants, once-only and rate-limited logging, WARN helpers, and probe-error helpers.

## Important APIs/data structures
`struct dev_printk_info` stores fixed-size subsystem and device names for printk metadata. With `CONFIG_PRINTK`, low-level emitters include `dev_vprintk_emit()`, `dev_printk_emit()`, `_dev_printk()`, and per-level `_dev_*()` functions. Public macros include `dev_emerg()`, `dev_alert()`, `dev_crit()`, `dev_err()`, `dev_warn()`, `dev_notice()`, `dev_info()`, `dev_dbg()`, `dev_vdbg()`, once variants, rate-limited variants, `dev_WARN()`, `dev_WARN_ONCE()`, `dev_err_probe()`, `dev_warn_probe()`, `dev_err_ptr_probe()`, and `dev_err_cast_probe()`.

## Control flow
Callers log with `dev_<level>()`; macros apply `dev_fmt()`, emit printk index metadata, and call the level-specific backend. `dev_dbg()` routes through dynamic debug, DEBUG builds, or a no-print format-checking path. Probe helpers log and return or wrap error values.

## Dependencies
The header depends on compiler format checking, ratelimit state, printk levels/indexing, dynamic debug configuration, `struct device`, `dev_name()`, `dev_driver_string()`, and error-pointer helpers.

## Integration points
It is included by `device.h` and used throughout drivers to attach log messages to device identity. Dynamic debug and printk index integration make log sites controllable and discoverable.

## Risks
Logging macros evaluate format arguments according to macro branches; disabled debug still preserves compile-time format checking through `dev_no_printk()`. Rate-limited macros create static state per call site. Probe helpers should be used consistently to avoid duplicate noisy logs for deferred probes.

## Test/build signals
Build signals include `CONFIG_PRINTK`, dynamic debug, `DEBUG`, and disabled-printk combinations. Runtime signals include correctly prefixed device messages, dynamic debug toggling, once/rate-limit behavior, and probe helper return values matching input errors.

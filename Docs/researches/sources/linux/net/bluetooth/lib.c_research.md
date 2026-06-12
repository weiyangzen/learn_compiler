# Research: sources/linux/net/bluetooth/lib.c

## Purpose

`lib.c` provides small exported utility functions shared by the Bluetooth kernel stack. It covers Bluetooth address byte-order conversion, translation between Bluetooth controller status codes and Linux errno values, and Bluetooth-prefixed logging helpers.

The file centralizes common behavior so protocol modules can use consistent error mapping and logging without duplicating switch tables or printk formatting.

## Important APIs/Data Structures

- `baswap(bdaddr_t *dst, const bdaddr_t *src)` reverses the six-byte order of a Bluetooth address.
- `bt_to_errno(__u16 code)` maps Bluetooth status/error codes to positive Linux errno constants, returning `0` for success and `ENOSYS` for unknown status codes.
- `bt_status(int err)` maps negative Linux errno values back to Bluetooth status bytes, returning the original value for nonnegative inputs and `0x1f` for unknown errors.
- `bt_info(const char *format, ...)`, `bt_warn(const char *format, ...)`, and `bt_err(const char *format, ...)` emit Bluetooth-prefixed log messages at info, warning, and error levels.
- Under `CONFIG_BT_FEATURE_DEBUG`, `bt_dbg_set(bool enable)`, `bt_dbg_get(void)`, and `bt_dbg(const char *format, ...)` manage and emit runtime-controlled Bluetooth debug logging.
- `bt_warn_ratelimited(const char *format, ...)` and `bt_err_ratelimited(const char *format, ...)` emit rate-limited warning and error logs.
- All public helpers are exported with `EXPORT_SYMBOL()`.

## Control Flow

`baswap()` treats the source and destination addresses as six-byte arrays and copies bytes in reverse order. It does not allocate memory, validate pointers, or handle overlap specially.

`bt_to_errno()` uses a switch on Bluetooth status code. Known codes are mapped to conventional errno meanings such as authentication/access failure, timeout, refused connection, unsupported feature, protocol error, reset, abort, and host down. Multiple Bluetooth status values can map to the same errno. Unknown values return `ENOSYS`.

`bt_status()` performs the reverse conversion for negative errno values. It returns nonnegative inputs unchanged, maps known negative errno values to Bluetooth status bytes, and returns `0x1f` for unspecified errors. The conversion is intentionally not one-to-one because `bt_to_errno()` collapses several Bluetooth codes into the same errno.

Logging helpers initialize a `va_list`, wrap it in `struct va_format`, and pass `%pV` to the appropriate printk helper. `pr_fmt` prefixes messages with `"Bluetooth: "`. Debug logging is compiled only under `CONFIG_BT_FEATURE_DEBUG` and returns immediately unless the static `debug_enable` flag is set.

## Dependencies

- `<net/bluetooth/bluetooth.h>` supplies `bdaddr_t`, Bluetooth type aliases, and public declarations for these helpers.
- `<linux/export.h>` supplies `EXPORT_SYMBOL()`.
- Kernel printk infrastructure supplies `pr_info()`, `pr_warn()`, `pr_err()`, rate-limited variants, `printk()`, `KERN_DEBUG`, and `struct va_format`.
- Standard kernel errno constants provide the mapping targets.
- `CONFIG_BT_FEATURE_DEBUG` controls whether debug state and `bt_dbg()` are compiled.

## Integration Points

- Bluetooth protocol modules call `baswap()` when converting between little-endian internal address order and display/wire order conventions.
- HCI, L2CAP, RFCOMM, and other Bluetooth layers can use `bt_to_errno()` to expose controller or protocol status failures through Linux socket/syscall-style errors.
- Code that needs to send Bluetooth status bytes back to controllers or peers can use `bt_status()` to convert Linux failure returns.
- Bluetooth logging macros and modules use `bt_info()`, `bt_warn()`, `bt_err()`, rate-limited variants, and optional `bt_dbg()` for consistent message formatting.
- Because the functions are exported, loadable Bluetooth-related modules can link against them.

## Risks

- Error mappings are lossy. Several Bluetooth status codes map to one errno, and `bt_status()` cannot reconstruct the original status value from that errno.
- Unknown Bluetooth status codes return `ENOSYS`, while unknown errno values return Bluetooth status `0x1f`; callers must treat those as fallback mappings rather than precise protocol semantics.
- `bt_status()` returns nonnegative inputs unchanged as an 8-bit status. Passing unexpected positive values larger than a valid Bluetooth status byte can truncate at the return type boundary.
- `baswap()` assumes valid non-NULL pointers to six-byte `bdaddr_t` objects. It does not guard against misuse or document overlapping source/destination behavior beyond the simple loop.
- Debug logging uses a global static boolean without locking. It is suitable for coarse runtime toggling but not for synchronized per-call tracing guarantees.
- Logging helpers trust printf-style format strings from callers; format mismatches remain normal kernel logging bugs.

## Test/Build Signals

- Build signals include successful export resolution for all non-conditional helpers and conditional debug helpers when `CONFIG_BT_FEATURE_DEBUG` is enabled.
- Unit-style tests can verify `baswap()` reverses exactly six bytes and that swapping twice recovers the original address.
- Mapping tests should cover success, each explicit Bluetooth status in `bt_to_errno()`, grouped aliases such as host-down and connection-refused statuses, and the unknown-code fallback.
- Reverse mapping tests should cover known negative errno inputs, nonnegative passthrough behavior, and default `0x1f` fallback.
- Logging behavior can be checked through dynamic or boot logs for the `"Bluetooth: "` prefix, rate limiting on repeated warnings/errors, and debug suppression unless `bt_dbg_set(true)` has enabled debug output in `CONFIG_BT_FEATURE_DEBUG` builds.

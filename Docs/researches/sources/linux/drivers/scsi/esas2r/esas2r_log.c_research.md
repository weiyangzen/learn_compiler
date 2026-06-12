# Research: sources/linux/drivers/scsi/esas2r/esas2r_log.c

## Purpose

`esas2r_log.c` provides the ESAS2R driver's logging backend. It maps driver-defined event levels to kernel log levels, formats messages with optional device identity, gates output through the `event_log_level` module parameter, and exposes a hexdump helper for firmware/event payloads.

## Important APIs and Data Structures

Public APIs are `esas2r_log`, `esas2r_log_dev`, and `esas2r_log_hexdump`. The private formatter is `esas2r_log_master`, and `translate_esas2r_event_level_to_kernel` maps `ESAS2R_LOG_CRIT`, `ESAS2R_LOG_WARN`, `ESAS2R_LOG_INFO`, `ESAS2R_LOG_DEBG`, and `ESAS2R_LOG_TRCE` to `KERN_*` prefixes.

The file owns `event_log_level`, a writable module parameter defaulting to `ESAS2R_LOG_DFLT`; `event_buffer`, a 1024-byte shared format buffer; and `event_buffer_lock`, a spinlock protecting that shared buffer.

## Control Flow

All formatted logging enters through `esas2r_log` or `esas2r_log_dev`, which build a `va_list` and call `esas2r_log_master`. If the requested level is higher than `event_log_level`, the message is suppressed and the call returns success.

For emitted messages, `esas2r_log_master` takes `event_buffer_lock`, clears the shared buffer, prefixes either `esas2r:` or `esas2r [driver, bus, dev]` with the translated kernel priority, appends the caller's formatted message with `vsnprintf`, prints the finished line with `printk`, and releases the lock.

`esas2r_log_hexdump` applies the same level gate, then calls `print_hex_dump` with offset prefixes and 16-byte rows.

## Dependencies

This file includes `esas2r.h`, which in turn supplies log-level constants and driver names. Kernel dependencies include module parameters, spinlocks, varargs formatting, `printk`, `print_hex_dump`, device metadata (`dev->driver`, `dev->bus`, `dev_name`), and the `__printf` format-checking annotation.

## Integration Points

The logging functions are used throughout the ESAS2R files in this work item for probe, ioctl, request failure, asynchronous event, reset, and target-change diagnostics. The companion `esas2r_log.h` wraps these functions with debug and trace macros that compile in or out based on `ESAS2R_DEBUG` and `ESAS2R_TRACE`.

`event_log_level` is a module-level integration point: probe and runtime verbosity can be tuned without changing call sites.

## Risks

`event_buffer` is global and protected by a spinlock, so logging while holding unrelated locks can increase lock hold time and can be sensitive if format expansion becomes expensive.

Device-aware formatting dereferences `dev->driver` and `dev->bus` conditionally but assumes the `struct device` pointer itself remains valid for the duration of the call.

`esas2r_log_hexdump` returns `1` even on normal success, while the formatted log helpers return `0` on success. Callers should not assume consistent success semantics across all three helpers.

Messages longer than the shared 1024-byte buffer are truncated by `vsnprintf`, which is appropriate for logging but can hide long firmware messages.

## Test and Build Signals

Build signals include format-string checking on `esas2r_log` and `esas2r_log_dev`, successful module parameter registration for `event_log_level`, and no missing ESAS2R log constants.

Runtime signals include default warning/critical output, correct suppression of info/debug/trace at default level, successful device-prefixed probe messages, and readable hexdumps for firmware asynchronous events when the requested level is enabled.
